# Suflör

Suflör, yabancılarla yapılan iş toplantılarını Türkçe konuşan ekipler için kolaylaştıran bir Windows ve macOS uygulamasıdır. Adını, sahnedeki oyuncuya repliğini fısıldayan kişiden alır.

- **Takip edin:** Karşı tarafın söylediklerini canlı Türkçe altyazı olarak gösterir. Konuşanın adını Teams'ten alır; ad yoksa kişileri sesinden ayırıp "Konuşmacı 1", "Konuşmacı 2" diye yazar.
- **Cevap verin:** Kısa İngilizce cevapları Türkçesiyle birlikte önerir. Türkçe yazdığınızı da sesli okuyabileceğiniz İngilizceye çevirir.
- **Hatırlayın:** Toplantının iki dilli dökümünü tutar, önemli anları yıldızlamanızı sağlar ve özet yazar.

Her şey kendi bilgisayarınızda çalışır; toplantının sesi ve metni bilgisayarınızdan çıkmaz.

## Hangi bilgisayarlarda çalışır?

| | |
|---|---|
| Windows | 10 veya 11, 64 bit. Windows 11'de denendi. Python 3.14 (64 bit) kullanır; yoksa kurulum yükler. |
| macOS (ön sürüm) | 14.2 veya sonrası, Apple Silicon ya da Intel. Yalnızca sanal Mac'lerde, kayıtlı konuşmalarla denendi: **Mac'in sesini kaydetme, mikrofon ve Teams toplantısı henüz gerçek bir Mac'te denenmedi.** |
| Bellek | İşlemciyle çalışırken yaklaşık 3,4 GB RAM |
| Ekran kartı | Şart değil. NVIDIA kart varsa konuşma tanıma (Türkçe hariç), çeviri ve öneriler kartta çalışır ve kart belleğinin yaklaşık 3 GB'ını kullanır. Kart yoksa ya da çalışmazsa uygulama işlemciyi kullanır. Kart için gereken dosyalar yalnızca uygun bir kart varsa indirilir (Maxwell veya daha yeni, CUDA 12 destekleyen sürücü). |
| Konuşan adları | Teams masaüstü uygulamasının canlı altyazı panelinden okunur. macOS bunun için bir kez izin ister; Mac'te gerçek bir toplantıda henüz denenmedi. Panel ya da izin yoksa kişiler sesinden ayrılıp numaralanır. |
| Desteklenmeyen | Linux; AMD, Intel ve Apple ekran kartıyla hızlandırma |

<a id="setup"></a>

## Kurulum

### Windows

1. [Sürümler sayfasından](https://github.com/lflonn/Suflor/releases/latest) `Suflor.exe` dosyasını indirip açın. Dosya imzalı olmadığı için Windows uyarı gösterebilir: **Ek bilgi > Yine de çalıştır**'ı seçin.
2. Klasörü seçip **Kur**'a basın. Yaklaşık 3 GB indirir ve diskte yaklaşık 3 GB yer kaplar; 5 GB boş yer gerekir. NVIDIA kart varsa yaklaşık 0,7 GB daha indirir ve toplam 4 GB kadar yer kaplar. Yarıda kesilirse kaldığı yerden devam eder.

Yönetici izni gerekmez. Bilgisayarda uygun bir Python yoksa kurulum onu kendi kullanıcı hesabınıza yükler. Uygulama seçtiğiniz klasöre kurulur; masaüstüne ve Başlat menüsüne kısayol konur.

Kurulumu onarmak için ya da klasörü taşıdıktan sonra, **Shift**'e basılı tutarak `Suflör.exe` dosyasını açın ve **Onar**'a basın.

### macOS

1. Terminal'i açıp şu satırı yapıştırın. Mac'inize uygun Suflör'ü ev klasörünüzdeki `Suflor` klasörüne indirir ve kurulumu başlatır:

   ```bash
   cd ~ && curl -fLo Suflor.zip "https://github.com/lflonn/Suflor/releases/latest/download/Suflor-mac-$(uname -m).zip" && unzip -q Suflor.zip && rm Suflor.zip && bash Suflor/Suflor.command
   ```

   Kurulum, Python dahil yaklaşık 3 GB indirir ve diskte yaklaşık 3 GB yer kaplar; 5 GB boş yer gerekir. Yarıda kesilirse `Suflor.command` dosyasını yeniden açın, kaldığı yerden devam eder.
2. **Başlat**'a bastıktan sonra macOS, Terminal'in sistem sesini kaydetmesi ve mikrofonu kullanması için izin ister. İkisine de izin verin. Reddettiyseniz *Sistem Ayarları > Gizlilik ve Güvenlik* bölümünden değiştirip uygulamayı yeniden açın. İzin yoksa macOS hata göstermez, yalnızca sessizlik verir.

Kurulum masaüstüne `Suflor` adlı bir kısayol koyar; macOS, Terminal'in masaüstü klasörüne erişmesi için izin isteyebilir. İzin vermezseniz `Suflor` klasöründeki `Suflor.command` dosyasını açın. Uygulama açıkken Terminal penceresi de açık kalır. Uygulama imzalı değildir: zip dosyasını tarayıcıyla indirirseniz macOS engeller.

Kurulumu onarmak için ya da klasörü taşıdıktan sonra Terminal'e `bash ~/Suflor/Suflor.command onar` yazın.

Windows'tan farkları: okunuş gösterilmez, her şey işlemcide çalışır ve tam ekran Teams penceresi altyazıların üstünü örter. Kısayollar Command+Return (cevap öner) ve Command+1, 2, 3 (cevap seç) tuşlarıdır.

### Kaldırma

**Ayarlar > Güncelleme > Suflör'ü kaldır** bölümünde **Kaldır…** düğmesine basın. Uygulama kapanır; uygulama, modeller ve kısayollar silinir. Transkriptleriniz, terimleriniz ve ayarlarınız, silinmesini işaretlemediyseniz klasörde kalır; aynı klasöre yeniden kurarsanız geri gelirler. Şifreli transkriptleri Suflör olmadan okumak için kaldırmadan önce metin olarak kaydedin. Klasördeki başka dosyalara dokunulmaz.

Uygulama açılmıyorsa:

- **Windows:** *Ayarlar > Uygulamalar > Yüklü uygulamalar* listesinden Suflör'ü kaldırın.
- **macOS:** Terminal'e `bash ~/Suflor/Suflor.command kaldir` yazın.

Windows'ta kurulumun yüklediği Python bilgisayarda kalır, çünkü başka programlar da kullanıyor olabilir. Gerekmiyorsa *Ayarlar > Uygulamalar* bölümünden kaldırabilirsiniz.

### Güncelleme

Uygulama açılırken ve açık kaldıkça 6 saatte bir GitHub'da yeni sürüm olup olmadığına bakar. Ne yapacağını **Ayarlar > Güncelleme** bölümünden seçersiniz:

| Seçenek | Ne olur? |
|---|---|
| **Bana sor** (varsayılan) | Önce sorar. **Güncelle**'ye basınca uygulama kapanır, güncellenir ve yeniden açılır. Dinlerken sormaz; soru **Durdur**'a basmanızı bekler. **Ertele** soruyu bir gün, toplamda en fazla 7 gün erteler. Bu süre dolunca güncelleme kendiliğinden iner ve uygulamanın bir sonraki açılışında kurulur. |
| **Otomatik kur** | Arka planda indirir, uygulamanın bir sonraki açılışında kurar. |

Denetleme kapatılamaz. **Şimdi denetle**, soruyu ertelemiş olsanız bile hemen bakar.

Ayarlarınız, transkriptleriniz, terimleriniz ve `hazir.py`, `cumleler.py`, `sozluk.py` dosyaları korunur. Bir güncelleme ancak Suflör'ün dijital imzasını taşıyorsa ve sonradan değiştirilmemişse kurulur. Windows'taki 1.0.0 sürümü kendini güncelleyemez: yeni `Suflor.exe` dosyasını açıp **Onar**'a basın.

## Kullanım

1. Suflör'ü masaüstündeki kısayoldan ya da klasöründeki `Suflör.exe` (macOS'ta `Suflor.command`) dosyasından açın.
2. **Başlat**'a basın. İngilizce konuşma Türkçeye çevrilir, Türkçe konuşma olduğu gibi yazılır.
3. Alttaki kutuya Türkçe yazıp **Enter**'a basın ve çıkan İngilizceyi sesli okuyun. Shift+Enter yeni satıra geçer.
4. Karşı taraf susunca altta Türkçesi yazan üç İngilizce cevap çıkar. Birine tıklayın (ya da Ctrl+1, 2, 3'e basın), büyük yazıyla açılır.

### Cevaplar ve öneriler

- İşlemciyle ilk öneri, konuşma bittikten yaklaşık 5-7 saniye sonra gelir; NVIDIA kartla daha hızlıdır. Karşı taraf yeniden konuşursa öneriler yeni sözlere göre baştan hazırlanır.
- Seçtiğiniz ya da yazdığınız İngilizce en az 15 saniye ekranda kalır. O sırada gelenleri görmek için **Yeni öneriler**'e basın.
- Cevap için sizinle ilgili bir bilgi gerekiyorsa yeri `___` olarak boş bırakılır.
- Sık sorulan toplantı sorularının (tanışma, buraya kadar soru var mı, ekran paylaşımı, uygun saat) hazır cevapları vardır. Bunları `app\hazir.py` dosyasından değiştirebilirsiniz.
- Eski bir altyazıya tıklayınca ona uygun öneriler gelir. Son 100 altyazıya geri kaydırabilirsiniz.
- **Otomatik öneri** anahtarı kendiliğinden gelen önerileri açıp kapatır. **Cevap öner** (Ctrl+Space) iki durumda da çalışır.
- Önerilerin üstündeki **Gizle**, pencerenin tamamını altyazılara bırakır; üst sıradaki **Öneriler** geri getirir. Gizliyken öneri hazırlanmaz. Seçiminiz hatırlanır; **Ayarlar > Altyazı** bölümünde de bulunur.
- Her öneriyi hem listede hem büyük yazıyla okurken kısaltabilir (**Kısalt**), kibarlaştırabilir (**Kibarlaştır**) ya da değiştirebilirsiniz (**Başka öner**).
- **Biraz düşüneyim** gibi zaman kazandıran hazır cümleler (F1-F6) hemen açılır. Bunları `app\cumleler.py` dosyasından değiştirebilirsiniz.
- Windows'un İngilizce (ABD) sesi yüklüyse büyük İngilizcenin altında yaklaşık Türkçe okunuşu da yazar.

### Altyazılar

- **Ayarlar > Performans > Altyazılar nasıl gelsin?** altyazının ne zaman çıkacağını belirler. **Performans** (varsayılan) altyazıyı kişi duraklayınca yazar. **Anlık** ise İngilizceyi kişi konuşurken yazar, duraklayınca Türkçesini ekler; uzun konuşmalarda biten cümleleri daha erken çevirir. O zamana kadar metin değişebilir ya da yanlış olabilir. Anlık, işlemciyi ve pili daha çok kullanır, öneriler de daha geç gelebilir.
- Bir duraklama İngilizce cümleyi bölerse ilk parça hemen çevrilir. Cümle devam edince aynı altyazının yerine cümlenin tamamının çevirisi gelir.
- **Ayarlar > Altyazı > Yazı boyutu** altyazıları ve büyük İngilizceyi büyütüp küçültür.
- **Küçült**, yalnızca son altyazıyı ve önerileri gösteren küçük bir pencere bırakır.
- Sol üstteki dört çubuk dinlerken yeşildir. Konuşma duyulunca sarıya dönüp hareket eder, sorun olunca mercan rengi olur.

### Terimler

Doğru duyulmasını ve çevrilmesini istediğiniz adları ve terimleri **Ayarlar > Altyazı > Terimler > Düzenle** ile ekleyin. Terimler `terimler.txt` dosyasında, her satırda bir tane olacak biçimde saklanır.

| Yazılışı | Etkisi |
|---|---|
| `Jane Smith`, `FortiGate` | Doğru duyulmasına yardım eder |
| `switch` | Doğru duyulur ve çeviride olduğu gibi kalır |
| `firewall = güvenlik duvarı` | Çeviride sizin karşılığınız kullanılır |

Yaklaşık 320 ağ ve ağ güvenliği terimi hazır gelir (`terimler-ag-guvenligi.txt`). Aynı pencerede, kendi terimlerinizin (**Sizin**) yanındaki **Ağ güvenliği** sekmesinde listelenir ve aranabilir. Hazır bir çeviriyi değiştirmek için terimi seçin, düzeltin ve **Ekle**'ye basın. İlk 40 teriminiz konuşma tanımaya ipucu olarak verilir. Fortinet gibi yaklaşık 45 üretici ve ürün adının sık görülen yanlış yazımları kendiliğinden düzeltilir. Yanlış çevrilen genel sözcükler için `app\sozluk.py` dosyasını kullanın.

### Transkript ve özet

- Konuşmalar saat, konuşan, Türkçesi ve İngilizce aslıyla `transkriptler` klasörüne **şifreli** yazılır; yalnızca sizin bilgisayar hesabınız açabilir, parola gerekmez. **Ayarlar > Transkript > Kayıtlı toplantılar** bunları uygulamada açar.
- Aynı pencerede bütün toplantılarda arayabilir, bir toplantıyı silebilir ya da **Kaydet…** ile şifresiz metin dosyası olarak çıkarabilirsiniz. **Eski kayıtları sil** ayarı 30 ya da 90 günden eski toplantıları kendiliğinden siler; başta kapalıdır.
- **Windows'u yeniden kurarsanız, hesabınız silinirse ya da dosyaları başka bir bilgisayara taşırsanız şifreli kayıtlar açılamaz.** Önce **Ayarlar > Transkript > Metin olarak kaydet…** ile kopyalarını alın.
- Önceki sürümlerin şifresiz kayıtları okunmaya devam eder. Aynı bölümdeki **Eskileri şifrele** onları da şifreler.
- Kendi sözleriniz mikrofondan tanınır ve **Ben** diye yazılır. Mikrofon **Başlat** ile açılır, **Durdur** ile kapanır. **Teams'te sesinizi kapatmak mikrofonu durdurmaz.** Transkript de mikrofon da **Ayarlar > Transkript** bölümünden kapatılabilir.
- **★ Önemli** (F8), son altyazıyı ya da tıkladığınız altyazıyı yıldızlar.
- **Özetle**, **Durdur**'dan sonra özet yazar. Özeti transkriptle karşılaştırın: küçük yerel model bazı şeyleri atlayabilir ya da yanlış anlayabilir. Yıldızlı cümleler özete değiştirilmeden girer.
- Kulaklık önerilir. Hoparlör kullanırsanız karşı tarafın sesi mikrofondan ayıklanır, ama iki taraf aynı anda konuşursa sözleriniz eksik kalabilir.
- Toplantıdakilere döküm tuttuğunuzu söyleyin; iş yerinizin kuralları onay gerektirebilir.

### Konuşan adları

Teams toplantısında canlı altyazıları açın (**Diğer > Altyazılar**, İngilizce Teams'te **More > Captions**). Uygulama adı o panelden okur, bu yüzden panel toplantı penceresinde görünür kalmalıdır.

**Mac'te** bunun için bir kez izin vermeniz gerekir: **Ayarlar > Altyazı > Adları Teams'ten oku** satırında **İzin ver…**'e basın ve açılan sayfada Terminal'e izin verin. macOS 27.3 ve sonrasında **Uygulamaları Seç** ile yalnızca Teams'i seçebilirsiniz. macOS bu izni okuma ve denetleme diye ayırmaz; Suflör yalnızca altyazı panelini okur, hiçbir düğmeye basmaz. İzin vermek zorunlu değildir.

Teams ad vermezse ya da ses başka bir yerden geliyorsa uygulama kişileri sesinden ayırır ve ortaya çıkış sırasına göre **Konuşmacı 1**, **Konuşmacı 2** diye yazar.

- Teams paneli açıkken bir altyazı, numara almadan önce Teams'teki adı en fazla 6 saniye bekler.
- Teams bir sesin adını iki kez verdiyse, Teams'in kaçırdığı altyazılarda da o ad kullanılır.
- Daha önce duyulmamış bir sesten gelen "Okay." gibi çok kısa sözler adsız kalır.
- İki kişi aynı anda konuşursa sözleri ayrılır ve her birine ayrı altyazı yazılır. Benzer sesler karışabilir; ayrılamazlarsa ikisi tek altyazıda, tek adla yer alır.
- **Durdur**'dan 30 dakikadan uzun süre sonra **Başlat**'a basarsanız ya da uygulamayı yeniden açarsanız numaralar 1'den başlar.

### Sorun giderme

**Ayarlar > Yardım** bölümünde başlangıç rehberi, kısa bir yardım ve **Sorun bildir** bulunur. Sorun bildir, sürümünüzü, seçimlerinizi ve son hataları bir metinde toplar; hiçbir şeyi kendiliğinden göndermez. Metni okuyup kopyalar, isterseniz [buradan](https://github.com/lflonn/Suflor/issues) iletirsiniz (herkes görür, GitHub üyeliği ister). Kurulum yarıda kalırsa aynı düğme kurulum penceresinde çıkar; macOS'ta metin `Suflor/kurulum-sorunu.txt` dosyasına yazılır.

- **Altyazı gelmiyor:** Teams'te *Ayarlar > Cihazlar > Hoparlör* bölümüne bakın ve uygulamadaki ses çıkışı listesinden aynı cihazı seçin.
- **Dil yanlış algılanıyor:** Sol üstte, duyulan dili gösteren menüyü açıp **İngilizce** ya da **Türkçe**'yi seçin.
- **Ekran kartı ile işlemci arasında geçiş:** **Ayarlar > Performans** bölümünden **Ekran kartı** ya da **İşlemci**'yi seçin. Geçiş birkaç saniye sürer, bu sırada altyazılar devam eder ve seçiminiz hatırlanır. Öneriler işlemcide daha yavaştır. `SUFLOR_ISLEMCI=1` ortam değişkeni işlemciyi zorunlu kılar.
- **Ekran kartı seçilemiyor:** Nedeni aynı sekmede yazar. Bilgisayara sonradan kart taktıysanız oradaki **Etkinleştir**'e basın; altyazılar sürerken yaklaşık 0,65 GB indirir. NVIDIA sürücüsünü yükledikten sonra **Yeniden denetle**'ye basın. Kart yalnızca bir süreliğine yoksa geri geldiğinde yeniden kullanılır.
- **Ayarları sıfırlamak:** `ayarlar.json` dosyasını silin.

## Bilinen sınırlar

- Yalnızca Teams'i değil, bilgisayarın çaldığı her sesi duyar.
- Kesintisiz konuşma en geç 8 saniyede bir bölünür. **Performans** seçiliyken altyazı ancak o zaman çıkar; **Anlık** seçiliyken İngilizcesi daha erken görünür.
- Aksan, gürültü ve üst üste konuşma hataları artırır. İngilizce ve Türkçe dışındaki diller İngilizce üzerinden çevrilir ve sonuç daha zayıftır.
- Öneriler küçük bir yerel modelden gelir; yanlış ya da yersiz olabilir. Söylemeden önce Türkçesini okuyun.

## Gizlilik

- **Kayıt:** Transkript açıksa konuşmanın metni ve konuşanların adları bu bilgisayardaki `transkriptler` klasörüne şifreli yazılır. Şifre bilgisayar hesabınıza bağlıdır: dosyayı kopyalayan ya da bilgisayarı başka hesapla açan okuyamaz, ama sizin hesabınızda çalışan bir program okuyabilir. Ses hiçbir zaman kaydedilmez.
- **Hata kaydı:** Sorunlar `hata.log` dosyasına yazılır: zaman, hatanın türü ve programın neresinde olduğu. Konuşmalar, adlar ve klasör yolları yazılmaz; dosya bilgisayarınızdan çıkmaz.
- **Bellekte kalanlar:** Konuşanları ayırmak için çıkarılan ses izleri, öneriler ve yazdığınız metinler diske yazılmaz.
- **Klasöre erişim:** Windows'ta bilgisayarın başka hesapları uygulamanın klasörünü açabiliyorsa kurulum erişimi sizinle ve yöneticilerle sınırlar. Mac'te klasörü yalnızca siz açabilirsiniz.
- **İnternet:** Yalnızca kurulum ve güncelleme için kullanılır; bağlantı yokken uygulama her zamanki gibi çalışır. Kurulum her şeyi bu deponun sürümlerinden indirir; yalnızca NVIDIA kartlı bilgisayarlar NVIDIA'nın kitaplıklarını NVIDIA'nın kendi sunucusundan ya da PyPI'deki paketlerinden alır. Güncelleme denetimi GitHub'daki sürüm listesini okur, sizinle ya da konuşmalarınızla ilgili hiçbir şey göndermez; kapatılamaz.
- **Teams:** Uygulama Teams'te oturum açmaz ve hiçbir düğmeye basmaz; yalnızca ekrandaki altyazı panelini okur.

## Lisans

Kurması ve kullanması ücretsizdir, ama açık kaynak değildir: kopyalanamaz, değiştirilemez ve dağıtılamaz. Ayrıntılar [LICENSE](LICENSE) dosyasındadır (İngilizce). Bu depoda kaynak kod yoktur, yalnızca [Sürümler](https://github.com/lflonn/Suflor/releases) sayfasındaki hazır uygulama bulunur. İndirilen modeller ve kitaplıklar kendi lisanslarını korur; bkz. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
