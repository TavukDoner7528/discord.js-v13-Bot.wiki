<div align="center">
  <h1>Bot Komut Ekleme</h1>
  <small>Not: <i>Eğer bot kurulumunu arıyorsanız: <a href="https://github.com/TavukDoner7528/discord.js-v13-Bot#kurulum">Tıkla!</a></i></small>
</div>

## Message Command

Eğer mesaj komutu eklemek istiyorsanız:<br><br>
[`commands/MessageCommands`](https://github.com/TavukDoner7528/discord.js-v13-Bot/tree/master/commands/MessageCommands)
```js
module.expors = {
  name: "komut", //* https://github.com/TavukDoner7528/discord.js-v13-Bot/wiki/Bot-Komut-Ekleme#name *//
  description: "açıklama", //* https://github.com/TavukDoner7528/discord.js-v13-Bot/wiki/Bot-Komut-Ekleme#description *//
  channel: "ID | DM | GUILD", //* https://github.com/TavukDoner7528/discord.js-v13-Bot/wiki/Bot-Komut-Ekleme#channel *//
  only: "ID | owners", //* https://github.com/TavukDoner7528/discord.js-v13-Bot/wiki/Bot-Komut-Ekleme#only *//
  userPermissions: [], //* https://github.com/TavukDoner7528/discord.js-v13-Bot/wiki/Bot-Komut-Ekleme#user-permissions *//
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

### Name

<table>
<thead>
  <tr>
    <th>Ad</th>
    <th>Parametreler</th>
    <th>Zorunlu mu?</th>
    <th>Varsayılan</th>
    <th>Açıklama</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>name</td>
    <td>Yok</td>
    <td>
      <span>Evet</span>
    </td>
    <td>
      <em>Yok</em>
    </td>
    <td>
      <p>Ne yazınca komut çağrılacak</p>
    </td>
  </tr>
</tbody>
</table>

### Description

<table>
<thead>
  <tr>
    <th>Ad</th>
    <th>Parametreler</th>
    <th>Zorunlu mu?</th>
    <th>Varsayılan</th>
    <th>Açıklama</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>description</td>
    <td>Yok</td>
    <td>
      <span>Hayır</span>
    </td>
    <td>
      <em>Yok</em>
    </td>
    <td>
      <p>Komutun açıklaması</p>
    </td>
  </tr>
</tbody>
</table>

### Channel

<table>
<thead>
  <tr>
    <th>Ad</th>
    <th>Parametreler</th>
    <th>Zorunlu mu?</th>
    <th>Varsayılan</th>
    <th>Açıklama</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>channel</td>
    <td>DM, GUILD, [kanal-id]*</td>
    <td>
      <span>Hayır</span>
    </td>
    <td>
      <em>Yok</em>
    </td>
    <td>
      <p>Bu komutun kullanılacağı kanal. DM: Özel Mesaj, GUILD: Sunucu</p>
    </td>
  </tr>
</tbody>
</table>

### Only

<table>
<thead>
  <tr>
    <th>Ad</th>
    <th>Parametreler</th>
    <th>Zorunlu mu?</th>
    <th>Varsayılan</th>
    <th>Açıklama</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>only</td>
    <td>owners, [kullanıcı-id]*</td>
    <td>
      <span>Hayır</span>
    </td>
    <td>
      <em>Yok</em>
    </td>
    <td>
      <p>Bu komutu kullanabilecek kişi. Eğer oraya owners yazarsanız sadece botun sahipleri kullanabilir.</p>
    </td>
  </tr>
</tbody>
</table>

### User Permissions

<table>
<thead>
  <tr>
    <th>Ad</th>
    <th>Parametreler</th>
    <th>Zorunlu mu?</th>
    <th>Varsayılan</th>
    <th>Açıklama</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>userPermissions</td>
    <td></td>
    <td>
      <span>Hayır</span>
    </td>
    <td>
      <em>Yok</em>
    </td>
    <td>
      <p>Komutun çalıştırılabilmesi için kullanıcıda olması gereken yetkiler. Bkz: <a href="https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS)">Permission Flags</a></p>
    </td>
  </tr>
</tbody>
</table>

### Bot Permissions

<table>
<thead>
  <tr>
    <th>Ad</th>
    <th>Parametreler</th>
    <th>Zorunlu mu?</th>
    <th>Varsayılan</th>
    <th>Açıklama</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>botPermissions</td>
    <td><em>Yok</em></td>
    <td>
      <span>Hayır</span>
    </td>
    <td>
      <em>Yok</em>
    </td>
    <td>
      <p>Komutun çalıştırılabilmesi için botta olması gereken yetkiler. Bkz: <a href="https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS)">Permission Flags</a></p>
    </td>
  </tr>
</tbody>
</table>
<br><br>

<small>*: [] bu işaretleri kullanma!</small>