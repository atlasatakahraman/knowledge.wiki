[English](Commands) · **Türkçe** · [Español](Commands-es) · [Português](Commands-pt) · [Français](Commands-fr) · [Deutsch](Commands-de)

Hepsi tek bir binary'nin, `knowledge`'ın komutlarıdır. `knowledge <verb> --help` komutun nasıl, ne zaman
ve neden kullanıldığını yazar, başka bir şey yapmaz. Bütün seçenekler, gerçek çıktılarıyla:
[docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md).
Bu sayfa README'nin Komutlar tablosudur; bir değişiklik önce repoya girer.

| Komut | Ne zaman | Neden |
|---|---|---|
| `find <query>` | vault'ta bir konuda ne yazdığını arıyorsun ve MOC'larda bulamadın; `--captures`, `--repo` ve `--code` saklanan çıktılarda, repo dokümanlarında ve sembollerde arar | tek komut notu ve ilgili parçayı getirir, dosyaları baştan sona okumak gerekmez |
| `graph <note> [<note>]` | iki notun nasıl bağlandığını ya da bir sembolün nerelerde kullanıldığını (`--code`) merak ediyorsun | index'ten ~25 ms'de gelir, hiçbir dosya okunmaz |
| `grep <regex> [<path>]` | bir checkout'ta ya da klasörde metin arıyorsun; sonucu `--glob`, `--context`, `--count`, `--files` ve `--json` ile biçimlersin | yalnızca git'in takip ettiği dosyalara bakar, yani `target/` ve `node_modules/` karışmaz; en fazla 200 satır yazar, dışarıda kalanı da söyler |
| `files <glob> [<path>]` | adı bir kalıba uyan dosyaları arıyorsun; `--size` ve `--mtime` birer sütun ekler | `grep` hangi dosyalara bakıyorsa onlar, sıralı, üstelik git'i başlatmadan |
| `size [<path>]` | bir klasörün boyutunu ya da dosyaların kaç satır olduğunu merak ediyorsun; `--each` her yola bir satır verir, `--bytes` satır saymayı atlar | `grep`'in baktığı dosyaların bayt, dosya ve satır sayısı, `target/` toplama girmez |
| `time -- <program>` | bir komutun ne kadar sürdüğünü merak ediyorsun; `--vs <program>` ikinci bir komutu onunla dönüşümlü ölçer | komutu 11 kere, doğrudan çalıştırır, yani shell'in eklediği süre karışmaz |
| `keep <label> --q <query>` | bir komutun çıktısı ~2.000 karakterden uzun ve sana bir kısmı lazım | context'e yalnızca ilgili bölümler girer, gerisi sonradan aranabilir |
| `fetch <url> --q <query>` | adresini bildiğin bir sayfayı okuyacaksın | sayfanın sorunla ilgili kısmı Markdown olarak gelir; özel ağ adresleri reddedilir |
| `code index` · `code duplicate` | bütün kod haritalarını tek seferde güncelleyeceksin ya da bir monorepo commit'inde kopya kod arıyorsun | semboller sıfır token'la bulunur; kopya, iki ayrı yerde bakım istemeden yakalanır |
| `index` | notlar oturum dışında değişti ya da `find`, var olduğunu bildiğin bir notu bulamıyor | bütün aramalar bu index'i kullanır, eski kalan satır eski metni getirir |
| `inject <text>` | bir prompt'a alakasız notlar geldi | prompt hook'unun yaptığının aynısını elle çalıştırır |
| `events <transcript>` | eski bir oturumda neye karar verildiğine bakıyorsun | megabaytlarca transcript yerine yalnızca önemli kısımlar gelir |
| `note log` · `note decision` | aracın hook çalıştırmıyor ya da bir karar kayda geçmemiş | hook'ların yazdığının aynısını yazar |
| `ledger list` · `ledger promote` | oturum başında bekleyen kararlar olduğu yazıyor | yakalanan karar ya kalıcı bir kayda dönüşür ya da elenir |
| `doctor` | bir tuhaflık sezince ilk iş; bir de kurulumdan ve güncellemeden sonra | hangi parçanın sessizce durduğunu söyleyen tek yer |
| `rules packs` · `add` · `lock` · `check` · `guard add` | işin değişti ve yeni bir kural grubu işine yarayacak, Hard-Rules'u düzenledin, kural kontrolü FAIL verdi ya da bir kuralın gerçekten uygulanması lazım | dosyada yazan kural tavsiyedir, her tool call'a bakan guard ise uygular |
| `setup --plan` · `--apply <id>` | yeni bir bilgisayar ya da araç, bir güncelleme, kurallarda bir değişiklik | sen planı okumadan hiçbir şey yazılmaz |
| `update --plan` | yeni sürüm var mı diye bakmak istedin | telemetri de otomatik güncelleme de yok |
| `config [<key>]` | bir script'e vault'un yolu lazım ya da bir hook yanlış klasöre bakıyor | her bilgisayarda tek kaynak, hiçbir yere elle yol yazılmaz |
| `records` | doctor'ın `auth` kontrolü hata veriyor; normalde hook'lar çalıştırır | kayıtlar öbür bilgisayarına ulaşır, kendi commit'lerin yine senin onayını bekler |
| `flush` · `compile` | flush uyarısı çıktı ya da bir günün notu eksik; normalde ikisini de hook'lar çalıştırır | flush edilmeyen oturum hiç hatırlanmaz |
| `post-bash --backfill <since>` | ajan olmadan, terminalde commit attın | her commit, sebebini anlatan metniyle vault'a girer |
| `hubs` | yeni bir nota `00-MOC-Root` üzerinden henüz ulaşılamıyor | bu sayfalar klasörlere bakılarak yazılır, elle tutulmaz |
| `usage` | bir ayın kaça geldiğini proje proje ya da 5 saatlik dilimlerle görmek istiyorsun | bilgisayarındaki transcript'lerden okunur, hiçbir yere gönderilmez |
| `mcp` | uygulaman MCP konuşuyor ama hook çalıştırmıyor; `setup` kaydını yapar | shell'i olmayan uygulamalar da aynı index'i ve kod haritasını kullanır |
| `hook <event>` | elle çalıştırılmaz, `setup` her aracı buna bağlar | bütün araçlar tek binary ile aynı vault'u kullanır |
| `--version` | kurulumdan ya da güncellemeden sonra, bir de hata bildirirken | aramanın (SQLite FTS5) çalışıp çalışmadığını da söyler |
