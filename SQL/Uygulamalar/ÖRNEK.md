
| Müşteri | Ad     | Telefon     |
| ------- | ------ | ----------- |
| 1       | Ayşe   | 05562209397 |
| 2       | Zeynep | 05562209397 |
[[CREATE TABLE]] müşteriler (     
müşteri INT primary key,
Ad VARCHAR(50),
Telefon VARCHAR(15),
);

| Ürün | Ürünadı  | Kategori | Fiyat |
| ---- | -------- | -------- | ----- |
| 1    | Tişört   | Giyim    | 350   |
| 2    | Ayakkabı | Ayakkabı | 1200  |
| 3    | Çanta    | Aksesuar | 800   |
- [[CREATE TABLE]] Ürünler (Urun INT [[PRIMARY KEY]], Ürün adı VARCHAR(100),Kategori VARCHAR(50),Fiyat DECIMAL(10,2));
- [[ALTER TABLE]] Ürünler ADD Marka VARCHAR(50);
- [[SELECT]] Kategori, COUNT( * ) FROM Ürünler [[GROUP BY]] Kategori;
- SELECT A.Ürün, B.Fiyat FROM Ürünler A [[JOIN]] Ürünler B ON A.Ürün=B.Ürün;
- [[INSERT INTO]] Ürün VALUES(6,'sweatshırt','giyim', 750)
- [[UPDATE]] Ürün SET Fiyat=990 WHERE Ürün=6;
- [[DROP TABLE]] Ürünler;

| Siparis | Muşteri | Toplam Tutar |
| ------- | ------- | ------------ |
| 1       | 1       | 1500         |
| 2       | 2       | 800          |
CREATE TABLE Siparişler (     
Sipariş INT  primary key,
Müşteri INT,
Toplam Tutar DECIMAL(10,2), 
FOREIGN KEY (Müşteri) REFERENCES  Müşteriler (Müşteri)
);
#uygulama #sql #ornek