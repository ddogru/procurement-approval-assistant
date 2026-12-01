# Satın Alma Onay Asistanı · Procurement Approval Assistant

> 🚧 **Geliştirme aşamasında / Work in progress.** Süreç analizi ve tasarım tamamlandı; uygulama geliştiriliyor.

## TR

Orta ölçekli bir üretim firmasında satın alma talep ve onay sürecini analiz eden, yeniden tasarlayan ve **yerel (internete çıkmayan) yapay zekâ** ile destekleyen bir iş akışı uygulaması.

- **Süreç analizi:** Mevcut durum (As-Is) ve hedef süreç (To-Be), sorun–etki analizi
- **Form ve iş akışı:** Talep formu, tutar ve kategoriye göre yapılandırılabilir onay kuralları, SLA takibi ve eskalasyon
- **ERP entegrasyonu:** Sahte ERP servisi üzerinden REST ile bütçe ve stok kontrolü
- **Yerel LLM (Ollama):**
  - Serbest metinden form doldurma
  - Prosedür dokümanları üzerinde RAG (pgvector), kaynak göstererek cevap
  - Onaycıya karar destek özeti
- **Darboğaz analizi:** Olay kayıtlarından adım bazında bekleme süreleri, SLA aşımları, süreç varyantları
- **Veri gizliliği:** Tüm yapay zekâ işlemleri yerelde; rol bazlı yetki, denetim kaydı

📄 Tasarım dokümanı: [docs/TASARIM.md](docs/TASARIM.md)

**Teknolojiler:** Next.js · NestJS · PostgreSQL + pgvector · Ollama (qwen2.5, bge-m3)

## EN

A purchase request and approval workflow for a mid-sized manufacturer. It covers process analysis (as-is / to-be), a configurable rule engine for multi-step approvals with SLA tracking, a mock ERP integration for budget and stock checks, and bottleneck analysis from the event log. A **local LLM (Ollama)** fills forms from free text, answers procedure questions with RAG and summarizes requests for approvers. No data leaves the machine.

Design document (Turkish): [docs/TASARIM.md](docs/TASARIM.md)

## Durum / Status

- [x] Süreç analizi ve tasarım dokümanı
- [ ] Proje iskeleti, veri modeli, sahte ERP
- [ ] Talep formu, kural motoru, onay akışı
- [ ] SLA, eskalasyon, olay kaydı
- [ ] Yerel LLM: form doldurma, RAG, onaycı özeti
- [ ] Darboğaz analizi
- [ ] UAT, kullanıcı kılavuzu, demo videosu
