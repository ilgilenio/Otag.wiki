**Otag.ready.then(** _İşlev_ **)**

Bir belge yüklenene kadar içine öge koyamayız. Bunun için **DOMContentLoaded** etkinliği ateşlenmiş olması gerekir.

```javascript
// Saf JavaScript ile yazılmış
let Öge=document.createElement('div'); 		//Belge yüklenirken oluşturuldu
Öge.className='Öge';


document.addEventListener('DOMContentLoaded',function(){
	document.body.appendChild(Öge); 	//Belge yüklenince eklendi.
});
```

Bu yazımın uzun olması sebebiyle O.ready Sözü vardır. 
Belge yüklendiğinde Söz çözümlenir. 


```javascript
//Otağ.JS ile yazılmış
let Öge='Öge'.init();

O.ready.then(body=>body.append(Öge));
```

Çözümlemede ilk girdi olarak **document.body** verilir. Bu kod yazarken kolaylık sağlamak içindir.