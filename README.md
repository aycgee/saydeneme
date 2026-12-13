# Web3 Veri Depolama (DApp)

Sayıları bir akıllı kontrata, yani blok zincirine kaydedip listeleyen küçük bir web uygulaması. Cüzdan bağlantısı MetaMask ile yapılır.

## Neler yapıyor?

- MetaMask cüzdanını bağlar ve adresi gösterir
- Kontrata sayı ekler (yalnızca kontrat sahibi ekleyebilir)
- Kayıtlı sayıları ve toplam kayıt sayısını listeler

## Kullanılan teknolojiler

- HTML, CSS, JavaScript
- Ethers.js 5.7
- MetaMask
- Akıllı kontrat (Sepolia test ağı)

**Kontrat adresi:** `0x6F6593FfE5ED5Ec97A6fFB9814E0Db029E88f0f1`

## Nasıl çalıştırılır?

1. Tarayıcıya MetaMask eklentisini kurun ve Sepolia test ağını seçin.
2. Projeyi indirin:
   ```bash
   git clone https://github.com/aycgee/saydeneme.git
   cd saydeneme
   ```
3. Yerel bir sunucu başlatın:
   ```bash
   python -m http.server 8000
   ```
4. Tarayıcıda `http://localhost:8000` adresini açın ve **MetaMask Bağla** butonuna basın.

> Listeyi görmek için cüzdan bağlamak yeterli. Sayı eklemek için kontratı yayınlayan cüzdan ve işlem ücreti için test ETH gerekir.
