## Otag.Disk

Herhangi bir veriyi aygıtın yerel veri yığınağında depolayabilmek ve depolanan bu verileri geri okuyabilmek için tasarlanmıştır.
Veri JSON formatına dönüştürülerek depolanır.

**O.Disk**'e RAM yerine Yerel Yığınakta tutulan bir değişken diyebiliriz


### Kullanım

```javascript
	O.Disk.Oğuzlar={
		Bozoklar:{
			Günhan:['Kayı','Bayat','Alkaevli','Karaevli']
			,Ayhan:['Yazır','Döğer','Dodurga','Yaparlı']
			,Yıldızhan:['Avşar','Kızık','Beğdili','Karkın']
		}
		,Üçoklar:{
			Gökhan:['Bayındır','Peçenek','Çavuldur','Çepni']
			,Dağhan:['Salur','Eymür','Alayuntlu','Yüregir']
			,Denizhan:['İğdir','Büğdüz','Yıva','Kınık']
		}
	}	//Yerel diske Oğuzlar'ı yaz

	O.Disk.Oğuzlar.Bozoklar.Ayhan // Yerel diskten Oğuzlar'ı oku
	// ['Yazır','Döğer','Dodurga','Yaparlı']
```


```javascript
	O.Disk[1]='Baş';
	O.Disk[2]='Taş';
	O.Disk['Toprak']='Toprak';
	
	delete O.Disk[2]; 		//Tekli silme
	O.Disk.rem([1,'Toprak']);	//Çoklu silme
```

### Uyarı
O.Disk ile yazacağınız veriler yerel yığınakta tutulduğu için belge veya tarayıcı kapatıldığında kaybolmaz.
Uygun kullanım için **Window.localStorage** araştırmanız/öğrenmeniz önerilir