# Satın Alma Talep ve Onay Asistanı: Tasarım Dokümanı

*Sürüm 0.1 · taslak · 30 Kasım 2026*

## 1. Amaç

Orta ölçekli bir üretim firmasında satın alma talebinin ilk girişinden son onayına kadar süren süreci analiz ediyoruz. Ardından bu süreci form, iş kuralları ve onay akışıyla yeniden tasarlıyoruz. Sisteme **yerel (internete çıkmayan)** bir yapay zekâ ekleyerek hem talep edenin hem onaycının işini hızlandırıyoruz.

Projenin ikinci amacı, VOLT Teknoloji'nin "Yapay Zeka ve İş Süreçleri Analisti" ilanındaki işin küçük ama gerçek bir örneğini göstermek. İlanın maddeleri ile projedeki karşılıkları şöyle:

| İlandaki beklenti | Projedeki karşılığı |
|---|---|
| Darboğaz analizi, iş birimleriyle süreç analizi | As-Is/To-Be süreç analizi (§3–4), darboğaz analizi modülü (§8) |
| Süreç modelleme, form tasarımı, workflow, iş kuralları | Talep formu, çok adımlı onay akışı, yapılandırılabilir kural motoru (§5–6) |
| Kapalı devre LLM (Ollama vb.), vektör veritabanı, RAG | Ollama + pgvector ile prosedür asistanı (§7) |
| ChatGPT/Claude kullanımı, prompt engineering | Sürümlenen prompt şablonları; proje Claude Code ile geliştiriliyor |
| SQL, veritabanı, API entegrasyonu | PostgreSQL; sahte ERP servisiyle REST entegrasyonu (§9) |
| Dokümantasyon disiplini, UAT, kullanıcı eğitimi | Bu doküman, UAT senaryoları, kullanıcı kılavuzu, demo videosu (§14) |
| Veri gizliliği, izole ağ, KVKK | Tamamen yerel çalışma, rol bazlı yetki, denetim kaydı (§11) |
| *(Artı)* ERP ve web servis entegrasyonu | Bütçe ve stok kontrolü için ERP API'si (§9) |
| *(Artı)* Yapay zekâ karar destek prototipi | Onaycıya özet ve risk notu (§7, AI-3) |

> **Not:** VOLT kendi BPM platformunu (Paperwork) kullanıyor. Bu proje aynı kavramları (form, akış, iş kuralı) bir platforma bağlı kalmadan, sıfırdan kurarak gösteriyor.

## 2. Senaryo

Hayali firma: **Ege Makina A.Ş.**, İzmir'de yaklaşık 250 çalışanı olan bir makine imalatçısı.

Bugün satın alma talepleri e-posta ve Excel ile ilerliyor:
- Talepler eksik bilgiyle geliyor; satın alma birimi açıklama istemek için talebi geri gönderiyor.
- Hangi tutarın kimden onay alacağı kişiden kişiye değişiyor. Yetki matrisi bir PDF'te duruyor, kimse okumuyor.
- Talebin kimin masasında beklediği bilinmiyor; acil talepler gecikiyor.
- Stokta olan malzeme tekrar satın alınıyor. Bütçe kontrolü ise sonradan, finansta yapılıyor.

## 3. Mevcut Durum (As-Is)

```mermaid
flowchart LR
    A[Çalışan e-posta/Excel ile talep yazar] --> B[Birim yöneticisi onaylar]
    B --> C{Satın alma: bilgi tam mı?}
    C -- hayır --> A
    C -- evet --> D[Finans bütçeyi kontrol eder]
    D --> E{Tutar yüksek mi?}
    E -- evet --> F[Genel Müdür onayı]
    E -- hayır --> G[Sipariş]
    F --> G
```

**Sorunlar:**

| Sorun | Etkisi |
|---|---|
| Eksik bilgiyle gelen talep | Talep geri dönüyor, döngü süresi uzuyor |
| Onay kuralları kişiye bağlı | Yanlış kişiden onay alınıyor ya da gereksiz onay bekleniyor |
| Talep durumu izlenemiyor | Darboğaz görünmüyor, SLA tanımlanamıyor |
| Stok kontrolü yok | Mükerrer alım |
| Bütçe kontrolü geç yapılıyor | Onaylanmış talep finansta reddediliyor |

## 4. Hedef Durum (To-Be)

```mermaid
flowchart LR
    A[Talep formu<br/>+ AI ile doldurma önerisi] --> V[Otomatik kontroller<br/>ERP: stok, bütçe]
    V --> R[Kural motoru<br/>onay zincirini belirler]
    R --> S[Sıralı onaylar<br/>+ AI özet, SLA takibi]
    S -- red --> X[Gerekçeli red]
    S -- onay --> P[Satın almaya aktarım]
    S -. SLA aşımı .-> E[Hatırlatma / eskalasyon]
```

## 5. Roller

| Rol | Ne yapar? |
|---|---|
| Talep Eden | Talep oluşturur, durumunu izler |
| Birim Yöneticisi | Kendi biriminin taleplerini onaylar |
| Finans | Bütçe etkisi olan talepleri onaylar |
| BT | BT donanım ve yazılım taleplerini onaylar |
| Genel Müdür | Yüksek tutarlı talepleri onaylar |
| Satın Alma Uzmanı | Onaylanan talebi siparişe dönüştürür, raporları görür |
| Sistem Yöneticisi | Kuralları, kullanıcıları ve dokümanları yönetir |

## 6. İş Kuralları

Kurallar koda gömülmüyor; veritabanındaki bir tabloda tutuluyor. Böylece süreç sahibi, yazılımcıya ihtiyaç duymadan kuralları değiştirebiliyor.

| # | Kural | Sonuç |
|---|---|---|
| R1 | Tutar ≤ 10.000 TL | Birim Yöneticisi |
| R2 | 10.000 TL < tutar ≤ 100.000 TL | Birim Yöneticisi → Finans |
| R3 | Tutar > 100.000 TL | Birim Yöneticisi → Finans → Genel Müdür |
| R4 | Kategori = BT donanım/yazılım | Zincire BT onayı eklenir |
| R5 | Talep birim bütçesini aşıyor (ERP) | Finans onayı zorunlu, gerekçe alanı zorunlu |
| R6 | Kalem stokta var (ERP) | Talep edene uyarı gösterilir, devam etmek için onay ister |
| R7 | Aciliyet = acil | Her adım için SLA 24 saat, normalde 72 saat |
| R8 | SLA aşıldı | Önce hatırlatma; 2× SLA aşılırsa bir üst onaycıya eskalasyon |
| R9 | Red | Gerekçe zorunlu |

*Eşik değerler örnektir ve değiştirilebilir.*

## 7. Yapay Zekâ Özellikleri

| # | Özellik | Nasıl çalışır? |
|---|---|---|
| AI-1 | **Serbest metinden form doldurma** | Kullanıcı derdini kendi cümlesiyle yazar ("Montaj hattı için 20 kutu nitril eldiven lazım, acil"). Model kategori, kalem, miktar ve aciliyet önerir. Kullanıcı öneriyi görüp düzeltir, sonra kaydeder. |
| AI-2 | **Prosedür asistanı (RAG)** | Satın alma yönetmeliği, yetki matrisi ve tedarikçi politikası dokümanları parçalara bölünür ve vektör veritabanına yazılır. "50 bin TL'lik laptop talebi kimlerden geçer?" gibi sorular **kaynak gösterilerek** cevaplanır. |
| AI-3 | **Onaycıya karar destek özeti** | Talep, bütçe durumu, stok bilgisi ve benzer geçmiş talepler 3–4 cümlelik bir özete ve risk notuna dönüşür. **Karar her zaman onaycıda kalır.** |
| AI-4 | *(Opsiyonel)* **Darboğaz raporunu yorumlama** | §8'deki istatistiklerden doğal dilde iyileştirme önerileri üretilir. |

**İlkeler:**
- Model yereldir (Ollama); hiçbir veri dışarı çıkmaz.
- Yapay zekâ yalnızca öneri verir, kararı insan verir.
- Her yapay zekâ çağrısı (girdi, çıktı, süre, model) loglanır.
- Prompt şablonları kodla birlikte sürümlenir.

## 8. Darboğaz Analizi (Endüstri Mühendisliği Modülü)

Onay akışındaki her adım bir olay kaydı (event log) satırı üretir: talep, adım, onaycı, başlangıç zamanı, bitiş zamanı, sonuç.

Bu kayıtlardan şunları hesaplıyoruz:
- Adım bazında ortalama ve medyan bekleme süresi, %90'lık dilim
- SLA aşım oranı (adım ve onaycı bazında)
- Uçtan uca döngü süresi; kategoriye ve tutar aralığına göre kırılımlar
- Süreç varyantları: en sık izlenen yollar, geri dönüş (rework) oranı
- En çok bekleten adım ve onaycı, yani darboğaz

Demo için 6 aylık sentetik veri üretiyoruz. Bu veriye bilerek bir darboğaz yerleştiriyoruz (ör. Finans'ta ay sonu yığılması) ve analizin onu bulduğunu gösteriyoruz.

## 9. Mimari

```mermaid
flowchart LR
    UI[Next.js arayüz] <--> API[NestJS API<br/>workflow + kural motoru]
    API <--> DB[(PostgreSQL<br/>+ pgvector)]
    API <--> LLM[Ollama<br/>LLM + embedding]
    API <--> ERP[Sahte ERP servisi<br/>/stock /budget /suppliers]
```

- **Ollama (8 GB RAM'e göre seçim):** Sohbet modeli olarak küçük ve çok dilli `qwen2.5:3b`, embedding için Türkçeyi destekleyen `bge-m3`. LLM sağlayıcısı soyut bir katmanın arkasında duruyor; şirket sunucusunda daha büyük bir model tek bir ayarla devreye alınabiliyor.
- **Sahte ERP:** Ayrı bir küçük servis. Gerçek bir ERP'ye nasıl bağlanılacağını taklit ediyor (REST, hata ve zaman aşımı senaryoları dahil).

## 10. Veri Modeli (ilk taslak)

`departments`, `users`, `roles`, `purchase_requests`, `request_items`, `approval_rules`, `approval_steps`, `process_events`, `documents`, `document_chunks (embedding vector)`, `ai_logs`

ERP tarafı (sahte servisin kendi verisi): `stock_items`, `department_budgets`, `suppliers`

## 11. Güvenlik ve KVKK

- Tüm yapay zekâ işlemleri yerel modelde yapılıyor; üçüncü taraf bir API kullanılmıyor.
- Rol bazlı yetkilendirme: herkes yalnızca kendi rolünün gördüğünü görüyor.
- Denetim kaydı: kim, neyi, ne zaman onayladı.
- Veri minimizasyonu: yapay zekâya yalnızca gereken alanlar gönderiliyor.
- RAG ile gelen doküman içeriği modele **talimat değil veri** olarak veriliyor (prompt injection'a karşı önlem).

## 12. Kapsam Dışı

Gerçek bir ERP bağlantısı, gerçek e-posta gönderimi (bildirimler sistem içinde simüle ediliyor), mobil uygulama, tek oturum açma (SSO).

## 13. Kabul Testi (UAT) Senaryolarından Örnekler

| # | Senaryo | Beklenen sonuç |
|---|---|---|
| UAT-01 | 8.000 TL'lik ofis malzemesi talebi | Yalnızca Birim Yöneticisi onayına gider |
| UAT-02 | 150.000 TL'lik laptop talebi | Birim Yöneticisi → BT → Finans → Genel Müdür |
| UAT-03 | Bütçeyi aşan talep | Gerekçe zorunlu, zincirde Finans var |
| UAT-04 | Stokta olan kalem | Uyarı görünür |
| UAT-05 | Acil talep 24 saat bekler | Hatırlatma oluşur |
| UAT-06 | Serbest metinle talep | Form alanları doldurulmuş olarak önerilir, kullanıcı düzeltebilir |
| UAT-07 | Prosedür sorusu | Doğru cevap verilir ve kaynak doküman gösterilir |

## 14. Teslimatlar

- GitHub reposu (public) ve README (TR + EN)
- Bu tasarım dokümanı, As-Is/To-Be süreç diyagramları
- UAT senaryoları ve sonuçları
- Kısa kullanıcı kılavuzu
- 3–5 dakikalık demo videosu
- Darboğaz analizi raporu (sentetik veri üzerinde)

## 15. Yol Haritası

| Tarih | İş |
|---|---|
| 1–2 Aralık | Kurulum (Ollama, PostgreSQL + pgvector), proje iskeleti, veri modeli, sahte ERP. *(Paralelde: Sun Chemical başvurusu, son gün 2 Aralık)* |
| 3–5 Aralık | Talep formu, kural motoru, onay akışı |
| 6–7 Aralık | Onaycı ekranları, SLA ve eskalasyon, olay kaydı |
| 8–9 Aralık | Ollama: form doldurma (AI-1), prosedür asistanı (AI-2) |
| 10–11 Aralık | Onaycı özeti (AI-3), darboğaz analizi |
| 12–14 Aralık | Dokümantasyon, UAT, demo videosu |
| 15–16 Aralık | CV ve ön yazıyı güncelleme, **başvuru** |

## 16. Açık Kararlar (Dilara)

1. **Proje adı:** Önerim `procurement-approval-assistant`, Türkçe adı "Satın Alma Onay Asistanı".
2. **Senaryo:** Hayali "Ege Makina A.Ş." uygun mu, yoksa başka bir sektör mü?
3. **Arayüz dili:** Türkçe öneriyorum (VOLT ve ilanı Türkçe). README iki dilli olur.
4. **Eşik değerler ve kurallar:** Gerçek iş deneyimine göre değiştirmek istediğin bir şey var mı?
