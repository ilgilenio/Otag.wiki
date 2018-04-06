> Bu Otağ alt kütüphanesi geliştirilmekte, s1.1'de tamamlanması amaçlanmaktadır.

**O.Page** : **Bet(_Sayfa_) Yöneticisi**

```javascript
let Betçi=O.Page();
```
### Yol tanımlama
Tanımlanan yol bir Öge, İşlev ya da başka bir yola yönlendirme olabilir. 
index ise ana bettir.

Aşağıdaki örnekte ana betten karşılama betine yönlendirme tanımladık.
```javascript
Betçi.routes.index='karşılama';       
Betçi.routes.karşılama='Öge'.init(); 

```
### Bet Taslağı

Bir Öge bet olduğunda **wakeUp**, **sleep**, **pageTitle** adlı özellikleri kullanışlı duruma gelir.

|||
|-|-|
|**wakeUp**| Öge uyanınca çağrılacak işlev|
|**sleep**| Öge ukuya geçerken çağrılacak işlev|
|**pageTitle**| Bet başlığı |

```javascript
...
Betçi.routes.atasözleri='Atasözleri Beti'.prop({
    pageTitle:'Atasözleri Beti',
    wakeUp:function(altyol){
        return this;
    },
    sleep:function(){
        return this;
    }
})
...
```
### Betler arası geçiş

.link yöntemi ile betten bete geçiş sağlanabilir.
```javascript
let Bağlantı = 'a.Bağlantı'.link('atasözleri');
```
### Bulunak çözümlemesi
O.Page() ilk kez çağrıldığı zaman bulunak çözümlemesi yapılır.
Öntanımlı olarak **#/yol/altyol** şeklindedir. İsterseniz çözümleyiciyi keyfinize göre değiştirebilirsiniz. O.Page ilk kez çağırırken yapabilirsiniz.

```javascript
let çözümleyicim='?yol₺/alt₺';       // https://localhost?Yertinç/Türkiye
let çözümleyicim='#/yol₺:alt₺';       // https://localhost/#/Merkür:Mimar%20Sinan%20Oyuntusu
let çözümleyicim='?:yol₺/alt₺';       // https://localhost?:Türkiye/Ankara
O.Page.bind({coz:çözümleyicim})
```