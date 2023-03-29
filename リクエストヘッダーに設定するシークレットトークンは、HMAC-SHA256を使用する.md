## リクエストヘッダーに設定するシークレットトークンは、HMAC-SHA256を使用する
### 参考リンク:https://www.geeksforgeeks.org/node-js-crypto-createhmac-method/
### Node.js crypto.createHmac() メソッド
<p>crypto.createHmac () メソッドは、指定された「アルゴリズム」と「キー」を使用する Hmac オブジェクトを作成するために使用されます。</p>

<p>Syntax:</p>

```javascript
crypto.createHmac( algorithm, key, options )
```

<div style="padding-top: 10px; padding-bottom: 10px;">
  Parameters: このメソッドは、上記および以下で説明する 3 つのパラメーターを受け入れます。
  <ul>
  <li>algorithm:プラットフォーム上のOpenSSLのバージョンで優先されるアクセス可能なアルゴリズムに依存します。文字列を返します。例はsha256、sha512などです。</li>
  <li>key:暗号化HMACハッシュの作成に使用される HMAC キーです。string、Buffer、TypedArray、DataView、またはKeyObjectを返します。また、それが KeyObject の場合、その型はシークレットでなければなりません。</li>
  <li>options:これはオプションのパラメーターであり、ストリームの動作を制御するために使用されます。オブジェクトを返します。</li>
</ul>
  Return Type: Hmacオブジェクトを返します。以下の例は、 crypto.createHmac() メソッドの使用を示しています。 
</div>
<div>
  <p>SecretToken Example:</p>
</div>

```javascript
curl -H "Access-token: XNZCt..."
http://localhost:3000/api/v1/downloads/chatbots?from_year_month=2023-01&to_year_month=2023-01
```

<div style="padding-top: 10px;">例：</div>

```javascript
// Includes crypto module
const crypto = require('crypto');

// Define the data and key
const params = 'from_year_month=2023-01&to_year_month=2023-01';
const key = 'abc';

// // Calling createHmac method
const hmac = crypto.createHmac('sha256', params);

// updating key
hmac.update(key);

// Encoding to be used
const digest = hmac.digest()

// converts the Buffer object into a Base64-encoded string
const encryptedSecretKey = Buffer.from(digest).toString('base64');

// Displays output
console.log(encryptedSecretKey);

#=> XNZCtOyxmx5L7Eir2r4xP300ODbhJER4rCm97uKx73k=
```
