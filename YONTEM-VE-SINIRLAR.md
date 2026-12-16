# Yöntem ve sınırlar

- 8 küme + 5 boşluk taraması + 2 eksik firma doğrulaması, toplam 15 bağımsız araştırma ajanı; 3 ayrı ajan 54 kaydı sıfırdan yeniden kontrol etti.
- Her ana liste kaydı: firmanın kendi Impressum/Kontakt sayfası + ticaret sicili/dizin gibi bağımsız ikinci kaynak sayfası + Türkiye/yat ilgisi sayfası okunarak doğrulandı.
- Arama araçları: SearXNG çok motorlu arama, Exa, Tavily, WebSearch; sayfa okuma: curl/Firecrawl/Crawl4AI/Playwright (yalnız normal JS sayfaları).
- Koruma duvarı (Cloudflare, CAPTCHA, 403, hız sınırı, giriş duvarı) aşılmadı.
- Merkez ülkesi Almanya olmayan kayıtlar `merkez_ulke` sütununda işaretli (TR, AT, CH, NL, FR, ES...).
- Aynı firma birden fazla kümede çıkarsa alan adına göre tek satır; `bulundugu_kumeler` hangi ajanlarda çıktığını gösterir.
- Bu depo önceki (15.12) Almanya araştırma deposundan BAĞIMSIZDIR; o sonuçlar bu listeye alınmadı.
