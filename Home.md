# KGM-Web-Scraping Sayfasına Hoşgeldiniz
#AccPo
Verilerinizi Netdata üzerinde tuttuktan sonra dilerseniz bu verileriniz üzerinde Ekleme/Silme/Güncelleme gibi işlemleri kolaylıkla ve Netdata'ya giriş yapmaksızın uygulamanız üzerinden yapabilirsiniz.
Bunu yapmak için öncelikle projenizi oluşturmanız ve bunu erişime açmanız gerekmektedir.Erişime açılan projenın apıkey'ini kullanmak üzere aldıktan sonra netdata da silmek , eklemek gibi temel işlemlerin soap envelope kodları ile işlemlerimizi kolayca gerçekleştiriyoruz.

#AccPo Veri Ekleme
Aşağıda örnek bir uygulama için AccPo oluşturduktan sonra veri eklemek istediğinizde kullanmanız gereken soap envelope kodu yer almaktadır. Farklı programlama dillerinde bu kodu dilediğiniz gibi kullanabilirsiniz. Bunun için tek yapmanız gereken projenizde bir AccPo oluşturmak ve uygulamanız üzerinden bir WebRequest oluşturmak.(Örnek:Çalışma Yapılan Yollar)

```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/InsertRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InsertRecord xmlns="http://tempuri.org/">
      <APIKey>f5fcaacb</APIKey>
      <InsertList>
        <AccPoKeyValuePair>
          <Key>dc_Bolge_Mudurlugu</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
        <AccPoKeyValuePair>
          <Key>dc_Yol_Kontrol_Kesim_No</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
        <AccPoKeyValuePair>
          <Key>dc_Bilgi</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
        <AccPoKeyValuePair>
          <Key>dc_Bildirim_Tarihi</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
     </InsertList>
 </InsertRecord>
</soap:Body>
</soap:Envelope>
```
#AccPo Veri Silme
AccPo ile veri silmek ekleme  gibidir. Projeniz için bir AccPo oluşturmanız ve uygulamanız içerisinde aşağıdaki kod bloğunu bize request olarak göndermeniz yeterlidir.
```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/CustomDelete"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CustomDelete xmlns="http://tempuri.org/">
      <APIKey>f5fcaacb</APIKey>
      <DeleteConditionsList>
        <WhereList>
          <Key>string</Key>
          <Operation>string</Operation>
          <Value>string</Value>
        </WhereList>
        <WhereList>
          <Key>string</Key>
          <Operation>string</Operation>
          <Value>string</Value>
        </WhereList>
      </DeleteConditionsList>
    </CustomDelete>
  </soap:Body>
</soap:Envelope>
```