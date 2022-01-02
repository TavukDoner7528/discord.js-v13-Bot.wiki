<div align="center">
  <h1>Bot Komut Ekleme</h1>
  <small>Not: <i>Eğer bot kurulumunu arıyorsanız: <a href="https://github.com/TavukDoner7528/discord.js-v13-Bot#kurulum">Tıkla!</a></i></small>
</div>

## Message Command

Eğer mesaj komutu eklemek istiyorsanız:<br><br>
[`commands/MessageCommands`](https://github.com/TavukDoner7528/discord.js-v13-Bot/tree/master/commands/MessageCommands)
```js
module.expors = {
  name: "komut", //* Ne yazınca komut çağrılacak *//
  description: "açıklama", //* Komutun açıklaması (zorunlu değil) *//
  channel: "ID | DM | GUILD", //* Bu komutun kullanılacağı kanal. Yazabilecekleriniz: DM, GUILD veya kanal id. DM: Sadece özel mesajlarda, GUILD ise sadece sunucularda çalışır. (Zorunlu Değil) *//
  only: "ID | owners", //* Bu komutu kullanabilecek kişi. Oraya owners veya kullanıcı id girebilirsiniz. Eğer oraya owners yazarsanız sadece botun sahipleri kullanabilir. (Zorunlu Değil) *//
  userPermissions: [], //* Komutu kullanacak kişide olması gereken yetkiler. bkz: https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS (Zorunlu Değil) *//
  botPermissions: [], //* Komutun çalıştırılabilmesi için bota gereken yetkiler (bkz: https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS) (Zorunlu Değil) *//
  cooldown: 10, //* Komutu bir daha kaç saniye sonra kullanılabilecek (Varsayılan: 5 saniye) *//
  async execute({ message, client, discord, args, Embed /* Bunların yeri fark etmez. Kullanmadıklarınızı çıkarabilirsiniz. */ }) {
    /**
    * args: Komutun argümanları
    */

    //* Çağrılacak komut *//
  }
}
```