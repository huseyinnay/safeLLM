# SafeLLM — Sıfır-Dış-Ağ (Zero-Egress) Yerel LLM & Şifreli Hafıza Platformu

**SafeLLM**, verinin tek bir baytının bile dış ağa çıkmamasını garanti altına alan, **5 bağımsız mikroservis/uygulama reposundan** oluşan, uçtan uca şifreli yerel yapay zeka platformudur.

Tüm backend servisleri (**4 ayrı Go reposu**) **%100 Go standart kütüphanesi (`stdlib`-only)** ile yazılmıştır; hiçbirinde `github.com/...` üçüncü parti Go bağımlılığı veya `go.sum` bulunmaz. PostgreSQL 17 bağlantıları bile özel olarak yazılmış sıfır-bağımlılıklı **PostgreSQL v3 (`SCRAM-SHA-256` + Extended Query)** istemcisi (`internal/pgwire`) üzerinden yapılır.

---

## Ekosistemdeki 5 Repo

| # | Repo | Rol | Teknoloji | Ağ & Erişim |
|---|---|---|---|---|
| 1 | **[safeLLMEngine](https://github.com/huseyinnay/safeLLMEngine)** | Çıkarım Motoru (Stateless GGUF LLM) | Go (`stdlib`), `llama.cpp` (CUDA / CPU) | `network_mode: none` · `api.sock` (`0600`) |
| 2 | **[safeLLMMemoryDatabase](https://github.com/huseyinnay/safeLLMMemoryDatabase)** | Kalıcı Kişi Hafızası (`user_memories`) | Go (`stdlib`), PostgreSQL 17 + `pgvector` | `internal: true` · `memory.sock` (`0600`) |
| 3 | **[safeLLMChatMemoryDatabase](https://github.com/huseyinnay/safeLLMChatMemoryDatabase)** | Çok Turlu Sohbet Geçmişi (`chat_sessions`, `chat_messages`) | Go (`stdlib`), PostgreSQL 17 | `internal: true` · `chat.sock` (`0600`) |
| 4 | **[safeLLMAuthGateway](https://github.com/huseyinnay/safeLLMAuthGateway)** | Auth, RBAC (`user`/`admin`), Audit Log, SSE BFF Gateway | Go (`stdlib`), PostgreSQL 17 | `auth_internal` (`internal: true`) + `127.0.0.1:8080` |
| 5 | **[safeLLMWeb](https://github.com/huseyinnay/safeLLMWeb)** | Sıfır-CDN Web Arayüzü (Sohbet, Hafıza, Admin Paneli) | React 19, TypeScript, Vite | `127.0.0.1:5173` → proxy `/api` → `127.0.0.1:8080` |

---

## Genel Mimari ve Konteynerler Arası İlişki

Platform toplam **8 sertleştirilmiş Docker konteyneri** ve **1 yerel web arayüzünden** oluşur. **8 konteynerin 7'si hosta hiçbir TCP portu açmaz**; aralarındaki servisler-arası iletişim yalnızca `0600` izinli **Unix Domain Socket (`AF_UNIX`)** ve dosya tabanlı **Docker Secrets** üzerinden kurulur.

```mermaid
flowchart TB
    Browser["Tarayıcı (Kullanıcı / Admin)"]
    Web["safeLLMWeb<br/>React + TypeScript + Vite<br/>127.0.0.1:5173 (Zero-CDN)"]

    Browser -->|"HTTP / SSE"| Web

    subgraph GW_NET["safeLLMAuthGateway"]
        Gateway["safellm-auth-gateway<br/>FROM scratch · 127.0.0.1:8080<br/>Auth · RBAC · Rate Limit · SSE BFF"]
        AuthPG["safellm-auth-postgres<br/>postgres:17-alpine<br/>auth_internal (internal: true)<br/>users · auth_sessions · admin_audit_logs"]
        Gateway <-->|"pgwire SCRAM-SHA-256<br/>(internal: true)"| AuthPG
    end

    Web -->|"/api/* (HttpOnly Cookie)"| Gateway

    subgraph CHAT_NET["safeLLMChatMemoryDatabase — chat_internal (internal: true)"]
        ChatSvc["safellm-chat-service<br/>FROM scratch · chat.sock<br/>AES-256-GCM (AAD: user+session+role)"]
        ChatPG["safellm-chat-postgres<br/>postgres:17-alpine<br/>chat_sessions · chat_messages"]
        ChatSvc <-->|"pgwire SCRAM-SHA-256<br/>(internal: true)"| ChatPG
    end

    subgraph MEM_NET["safeLLMMemoryDatabase — memory_internal (internal: true)"]
        MemSvc["safellm-memory-service<br/>FROM scratch · memory.sock<br/>AES-256-GCM (AAD: user_id) + Local 256d Embed"]
        MemPG["safellm-memory-postgres<br/>pgvector/pgvector:pg17<br/>user_memories (HNSW cosine)"]
        MemSvc <-->|"pgwire SCRAM-SHA-256<br/>(internal: true)"| MemPG
    end

    subgraph ENG_NET["safeLLMEngine — network_mode: none (Sıfır Ağ Kartı)"]
        EngGW["safellm-gateway<br/>FROM scratch · api.sock<br/>GGUF Doğrulama · Path Scrub"]
        EngLlama["safellm-engine<br/>llama-server (LLAMA_CURL=OFF)<br/>NVIDIA CUDA / CPU · tmpfs engine.sock"]
        EngGW <-->|"AF_UNIX tmpfs<br/>engine.sock (0600)"| EngLlama
    end

    Gateway -->|"AF_UNIX chat.sock<br/>+ chat_api.token"| ChatSvc
    Gateway -->|"AF_UNIX memory.sock<br/>+ memory_api.token"| MemSvc
    Gateway -->|"AF_UNIX api.sock<br/>+ api.token (models/switch)"| EngGW

    ChatSvc -->|"AF_UNIX memory.sock<br/>(GET memories + async POST /extract)"| MemSvc
    ChatSvc -->|"AF_UNIX api.sock<br/>(/v1/chat/completions)"| EngGW
    MemSvc -->|"AF_UNIX api.sock<br/>(çıkarım & /v1/ask)"| EngGW
```

---

## Uçtan Uca Çalışma Mantığı: Bir Sohbet Mesajının Yaşam Döngüsü

Kullanıcı `safeLLMWeb` üzerinden bir mesaj gönderdiğinde sistemin 5 katmanı şu sırayla çalışır:

```mermaid
sequenceDiagram
    autonumber
    participant U as Tarayıcı (safeLLMWeb)
    participant G as safeLLMAuthGateway
    participant C as safeLLMChatMemoryDatabase
    participant M as safeLLMMemoryDatabase
    participant E as safeLLMEngine (CUDA)

    U->>G: POST /api/chat/stream (HttpOnly Cookie + message)
    G->>G: SHA-256 cookie doğrula (auth_db)<br/>user_id sunucudan çıkarılır · max 3 eşzamanlı istek kontrolü
    G->>C: AF_UNIX chat.sock (user_id + session_id + message)
    C->>C: Oturum sahipliği doğrula (başkasının oturumuysa 403)<br/>Son N şifreli mesajı AES-256-GCM ile çöz (chat_db)
    C->>M: AF_UNIX memory.sock → GET /v1/users/{id}/memories
    M->>M: user_memories satırlarını AAD=user_id ile çöz (memory_db)
    M-->>C: Kullanıcının kalıcı hafıza kayıtları
    C->>E: AF_UNIX api.sock → POST /v1/chat/completions<br/>[System + Kalıcı Hafıza + Oturum Geçmişi + Yeni Mesaj]
    E->>E: engine.sock (tmpfs) → llama-server (GGUF / CUDA)
    E-->>C: Yanıt / Token Akışı
    C->>C: Kullanıcı mesajı + Asistan yanıtını AES-256-GCM<br/>(AAD=user:session:role) ile şifrele & chat_db'ye yaz
    C-->>M: (Arka Plan / Async) POST /v1/users/{id}/extract
    M->>E: (Arka Plan) Çoklu-gerçek + çelişki (replaces_id) çıkarımı
    M->>M: Yeni gerçekleri şifrele, çelişen eski kaydı sil (memory_db)
    C-->>G: Yanıt / SSE delta akışı
    G-->>U: SSE (meta → delta → done)
```

---

## Her Bir Reponun Detaylı Çalışma Mantığı

### 1. `safeLLMEngine` — Sıfır-Dış-Ağ GGUF Çıkarım Motoru
- **Repo:** [github.com/huseyinnay/safeLLMEngine](https://github.com/huseyinnay/safeLLMEngine)
- **Konteynerler:** `safellm-engine` (CUDA/CPU `llama-server`) + `safellm-gateway` (`FROM scratch`, ~8 MB).
- **Nasıl Çalışır?**
  - `llama-server` derlenirken **`LLAMA_CURL=OFF`** ile ağ/indirme kabiliyeti tamamen kapatılır.
  - Her iki konteyner **`network_mode: none`** (sıfır ağ arayüzü) ve `read_only: true` ile başlar.
  - `safellm-gateway` başlarken `.gguf` modelinin ikili başlığını (`GGUF` magic, sürüm v2/v3, mimari, tensör sayısı), symlink kaçışını ve isteğe bağlı `SHA-256` özetini çevrimdışı doğrular.
  - İki konteyner arasındaki `engine.sock` asla diske yazılmaz; tamamen RAM (`tmpfs`, `mode=0700`) üzerindedir.
  - Dış servislere yalnızca `./run/api/api.sock` (`0600`) üzerinden OpenAI uyumlu `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/models`, `/v1/health` uçlarını sunar.
  - İstek/yanıt tamponları işlem bitiminde `0x00` ile silinir (`wipeBytes`), yerel dosya yolları yanıtlardan maskelenir ve hiçbir prompt loglanmaz.

### 2. `safeLLMMemoryDatabase` — Şifreli Kalıcı Kişi Hafızası
- **Repo:** [github.com/huseyinnay/safeLLMMemoryDatabase](https://github.com/huseyinnay/safeLLMMemoryDatabase)
- **Konteynerler:** `safellm-memory-postgres` (`pgvector/pgvector:pg17`) + `safellm-memory-service` (`FROM scratch`).
- **Nasıl Çalışır?**
  - Her iki konteyner yalnızca **`internal: true`** (`memory_internal`) Docker ağındadır; hosta hiçbir port açılmaz.
  - **Kriptografik Kullanıcı İzolasyonu:** `user_memories` tablosunda açık metin (plaintext) tutulmaz. Her bilgi rastgele 96-bit CSPRNG `nonce` ile **AES-256-GCM** şifrelenir ve **`user_id` değeri AAD (Additional Authenticated Data)** olarak bağlanır. Bir satır başka bir `user_id` ile çözülmeye çalışılırsa GCM doğrulaması başarısız olur.
  - **Tekilleştirme (Dedup):** Master anahtardan türetilen domain-ayrımlı bir alt anahtarla `HMAC-SHA256(user_id, normalized_fact)` (`fact_hash`) hesaplanır.
  - **Çevrimdışı Vektör Araması:** Dış embedding API'sine ihtiyaç duymadan Türkçe uyumlu 256 boyutlu yerel feature-hashing vektörü (`internal/embed`) üretilir ve `pgvector` HNSW kosinüs indeksi (`<=>`) ile sorgulanır.
  - **Akıllı Arka Plan Çıkarımı & Çelişki Güncellemesi:** `POST /v1/ask` ve `POST /v1/users/{id}/extract` çağrıları yanıtı bekletmeden arka plan işçi havuzunu tetikler. Çıkarım motoru kullanıcının mevcut hafızasını görerek tek mesajdaki tüm bilgileri (`profile`, `work`, `preference`, `goal`, `general`) ayıklar ve çelişen eski kayıtları (ör. *"Ankara'da yaşıyor"* → *"Artık İzmir'de yaşıyorum"*) `replaces_id` ile otomatik olarak güncelleyip eskisini siler.
  - **Uç Noktalar (`memory.sock`):** `GET /v1/health`, `POST /v1/ask`, `POST /v1/users/{id}/extract`, `GET /v1/users/{id}/memories`, `DELETE /v1/users/{id}/memories`, `DELETE /v1/users/{id}/memories/{memory_id}`.

### 3. `safeLLMChatMemoryDatabase` — Şifreli Çok Turlu Sohbet Geçmişi
- **Repo:** [github.com/huseyinnay/safeLLMChatMemoryDatabase](https://github.com/huseyinnay/safeLLMChatMemoryDatabase)
- **Konteynerler:** `safellm-chat-postgres` (`postgres:17-alpine`) + `safellm-chat-service` (`FROM scratch`).
- **Nasıl Çalışır?**
  - Her iki konteyner yalnızca **`internal: true`** (`chat_internal`) ağındadır; hosta port açmaz.
  - **Veri Modeli:** `chat_sessions` (şifreli oturum başlığı, `AAD = user_id + session_id`) ve `chat_messages` (şifreli kullanıcı/asistan mesajları, `AAD = user_id + session_id + role`).
  - **Oturum Sahipliği & İzolasyon:** `session_id` verilmezse CSPRNG tabanlı UUID v4 üretilir. Bir kullanıcı başka bir kullanıcıya ait `session_id` ile yazmaya veya okumaya çalışırsa **`403 Forbidden`** döner.
  - **3 Servisli Orkestrasyon:** Her `POST /v1/chat` isteğinde `memory.sock` üzerinden uzun süreli hafızayı çeker, kendi şifreli DB'sinden son `N` sohbet mesajını çözer, `api.sock` üzerinden `safeLLMEngine`'e gönderir, yeni turu şifreli kaydeder ve arka planda `memory.sock/v1/users/{id}/extract` çağrısıyla uzun süreli hafızayı besler.
  - **Uç Noktalar (`chat.sock`):** `GET /v1/health`, `POST /v1/chat`, `GET /v1/users/{id}/sessions`, `GET /v1/users/{id}/sessions/{session_id}/messages`, `DELETE /v1/users/{id}/sessions/{session_id}`, `DELETE /v1/users/{id}/sessions`.

### 4. `safeLLMAuthGateway` — Tek Giriş Kapısı (Auth + RBAC + Audit + SSE BFF)
- **Repo:** [github.com/huseyinnay/safeLLMAuthGateway](https://github.com/huseyinnay/safeLLMAuthGateway)
- **Konteynerler:** `safellm-auth-postgres` (`postgres:17-alpine`, `auth_internal` `internal: true`) + `safellm-auth-gateway` (`FROM scratch`, yalnızca `127.0.0.1:8080`).
- **Nasıl Çalışır?**
  - Tüm sistemin HTTP dünyasına açılan **tek kapısıdır**; tarayıcı iç servislerin Unix soketlerini ve `/run/secrets/` iç token'larını asla görmez.
  - **Kimlik Doğrulama & Oturum:** Parolalar **PBKDF2-HMAC-SHA256** (210.000 iterasyon + 128-bit CSPRNG salt) ile hash'lenir. Giriş sonrası `HttpOnly` oturum cookie'si verilir; `auth_sessions` tablosunda token'ın yalnızca `SHA-256` özeti saklanır.
  - **Sıfır Güven `user_id`:** `/api/chat`, `/api/chat/stream`, `/api/sessions` ve `/api/memories` uçlarında `user_id` asla istemciden alınmaz; yalnızca doğrulanmış sunucu oturumundan okunur.
  - **RBAC, Audit Log & KVKK Silme:** `user` ve `admin` rolleri ayrılmıştır. Admin başka bir kullanıcının sohbetini/hafızasını incelediğinde, rol/durum değiştirdiğinde veya model geçişi yaptığında `admin_audit_logs` tablosuna değiştirilemez denetim kaydı düşülür (mesaj içeriği loglanmaz). `DELETE /api/admin/users/{id}` çağrısı kullanıcıyı **`chat.sock` + `memory.sock` + `auth_db`** üzerinden kademeli olarak tamamen siler.
  - **SSE Akışı & Hız Sınırı:** `POST /api/chat/stream` ile anlık token akışı (`meta`, `delta`, `done`, `error`), kullanıcı başına en fazla 3 eşzamanlı sohbet sınırı, login rate-limiting (`429 Retry-After`), CORS + Origin CSRF koruması ve `/api/admin/models/switch` ile çalışma zamanı model geçişi sunar.

### 5. `safeLLMWeb` — Sıfır-CDN Web Arayüzü
- **Repo:** [github.com/huseyinnay/safeLLMWeb](https://github.com/huseyinnay/safeLLMWeb)
- **Teknoloji:** React 19, TypeScript, Vite (sadece yerel `127.0.0.1:5173`, `/api` isteklerini `127.0.0.1:8080` üzerine proxy'ler).
- **Nasıl Çalışır?**
  - Hiçbir harici CDN, Google Fonts, analitik veya telemetri çağrısı yapmaz (**Zero-External-CDN**).
  - `credentials: 'include'` ile `HttpOnly` cookie oturumu kullanır; `ReadableStream` üzerinden `POST /api/chat/stream` SSE akışını canlı render eder.
  - Kullanıcı ekranında sohbet oturumları, kişisel hafıza listeleme/silme; admin ekranında kullanıcı yönetimi, audit log görüntüleme ve canlı model seçimi/değiştirme akışlarını sunar.

---

## Konteynerler Arası Bağlantı Matrisi

| Kaynak | Hedef | İletişim Yolu | Kimlik Doğrulama / Secret | Host Portu |
|---|---|---|---|---|
| `safeLLMWeb` (Tarayıcı) | `safellm-auth-gateway` | HTTP / SSE (`127.0.0.1:8080`) | `HttpOnly` Session Cookie + Origin/CORS | `127.0.0.1:8080` |
| `safellm-auth-gateway` | `safellm-auth-postgres` | `auth_internal` (`internal: true`) | `pgwire` SCRAM-SHA-256 (`auth_db_password`) | Yok |
| `safellm-auth-gateway` | `safellm-chat-service` | `AF_UNIX` (`chat.sock`) | Bearer `chat_api.token` | Yok |
| `safellm-auth-gateway` | `safellm-memory-service` | `AF_UNIX` (`memory.sock`) | Bearer `memory_api.token` | Yok |
| `safellm-auth-gateway` | `safellm-gateway` | `AF_UNIX` (`api.sock`) | Bearer `api.token` | Yok |
| `safellm-chat-service` | `safellm-chat-postgres` | `chat_internal` (`internal: true`) | `pgwire` SCRAM-SHA-256 (`chat_db_password`) | Yok |
| `safellm-chat-service` | `safellm-memory-service` | `AF_UNIX` (`memory.sock`) | Bearer `memory_api.token` | Yok |
| `safellm-chat-service` | `safellm-gateway` | `AF_UNIX` (`api.sock`) | Bearer `api.token` | Yok |
| `safellm-memory-service` | `safellm-memory-postgres` | `memory_internal` (`internal: true`) | `pgwire` SCRAM-SHA-256 (`db_password`) | Yok |
| `safellm-memory-service` | `safellm-gateway` | `AF_UNIX` (`api.sock`) | Bearer `api.token` | Yok |
| `safellm-gateway` | `safellm-engine` | `AF_UNIX` RAM `tmpfs` (`engine.sock`) | Aynı UID/GID + `0600` soket + `network_mode: none` | Yok |

---

## Ortak Güvenlik Sertleştirmeleri (Defense-in-Depth)

1. **Sıfır Üçüncü Parti Go Bağımlılığı:** 4 Go reposunda da harici paket (`go.sum`) yoktur; tedarik zinciri ve gizli `init()` telemetri riski ortadan kaldırılmıştır.
2. **Sıfır-Dış-Ağ Garantisi:**
   - `safeLLMEngine` konteynerleri `network_mode: none` ile çalışır.
   - 3 PostgreSQL veritabanı (`memory_db`, `chat_db`, `auth_db`) ile `memory-service` ve `chat-service` yalnızca `internal: true` ağlardadır; `/proc/net/route` üzerinde default route varsa servis başlamayı reddeder (`--require-zero-egress=true`).
   - Go çalışma zamanında `http.DefaultTransport` kapatılır, PostgreSQL bağlantıları `PrivateOnlyDialContext` ile yalnızca loopback/RFC1918 IP'lere kısıtlanır.
3. **Bellek & Log Gizliliği:**
   - Linux `RLIMIT_CORE=0`, `PR_SET_DUMPABLE=0` ve `PR_SET_NO_NEW_PRIVS=1` fail-closed uygulanır.
   - `http.Server.ErrorLog` `log.New(io.Discard, "", 0)` ile tamamen susturulur; prompt, yanıt veya çözülmüş hafıza hiçbir yerde loglanmaz.
   - Tüm secret dosyaları (`0600`/`0400`) izin ve symlink denetiminden geçer; geçici bellek tamponları `Wipe` ile sıfırlanır.
4. **Minimal Saldırı Yüzeyi:** Tüm Go servisleri shell, `curl`, `wget` içermeyen `FROM scratch` imajlarında `read_only: true`, `cap_drop: [ALL]` ve `no-new-privileges:true` ile çalışır.

---

## Sıfırdan Kurulum ve Başlatma Sırası

Tüm repoları aynı üst dizine yan yana klonlayın (varsayılan göreli yollar `../safeLLMEngine`, `../safeLLMMemoryDatabase`, `../safeLLMChatMemoryDatabase` şeklinde eşleşir):

```bash
mkdir -p safellm-platform && cd safellm-platform

git clone https://github.com/huseyinnay/safeLLMEngine.git
git clone https://github.com/huseyinnay/safeLLMMemoryDatabase.git
git clone https://github.com/huseyinnay/safeLLMChatMemoryDatabase.git
git clone https://github.com/huseyinnay/safeLLMAuthGateway.git
git clone https://github.com/huseyinnay/safeLLMWeb.git
```

### 1. GGUF Modelini İndir (`safeLLMEngine/models/`)
```bash
mkdir -p safeLLMEngine/models
umask 077
curl -fL -o safeLLMEngine/models/qwen2.5-7b-instruct-q4_k_m.gguf \
  "https://huggingface.co/bartowski/Qwen2.5-7B-Instruct-GGUF/resolve/main/Qwen2.5-7B-Instruct-Q4_K_M.gguf"
chmod 600 safeLLMEngine/models/qwen2.5-7b-instruct-q4_k_m.gguf
```

### 2. Servisleri Bağımlılık Sırasıyla Ayağa Kaldır
Her `./up.sh` betiği eksik gizli anahtarları (`0600`) otomatik üretir ve kendi konteynerlerini başlatır:

```bash
# 1) Çıkarım motoru (CUDA varsa otomatik CUDA, yoksa CPU)
(cd safeLLMEngine && ./deploy/up.sh)

# 2) Kalıcı kişi hafızası (PostgreSQL + pgvector + Go servisi)
(cd safeLLMMemoryDatabase && ./up.sh)

# 3) Şifreli çok turlu sohbet geçmişi
(cd safeLLMChatMemoryDatabase && ./up.sh)

# 4) Auth + RBAC + Audit + SSE BFF Gateway (127.0.0.1:8080)
(cd safeLLMAuthGateway && ./up.sh)
```

### 3. Web Arayüzünü Başlat (`safeLLMWeb`)
```bash
cd safeLLMWeb
npm install
npm run dev
```

Tarayıcıdan **`http://127.0.0.1:5173`** adresini açın. İlk oluşturulan `admin` parolasını görmek için:
```bash
cat safeLLMAuthGateway/secrets/bootstrap_admin_password.txt
```

### 4. Tüm Platformun Sağlık Doğrulaması
```bash
curl http://127.0.0.1:8080/api/health
```
Tüm katmanların (`postgres`, `chat_service`, `memory_service`, `safellm`) sağlıklı olduğunu ve 8 konteynerin ayakta olduğunu `docker ps` ile doğrulayabilirsiniz.
