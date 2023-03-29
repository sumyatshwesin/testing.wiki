## リクエストヘッダーに設定するシークレットトークンは、HMAC-SHA256を使用する
### 1.Javascript暗号化されたパラメータとシークレットキー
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
<div><p>Javascript Example:</p></div>

```javascript
// Includes crypto module
const crypto = require('crypto');

// Define the data and key
const params = 'from_year_month=2023-01&to_year_month=2023-01';
const key = 'abc';

// Calling createHmac method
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

curl -H "Access-token: XNZCtOyxmx5L7Eir2r4xP300ODbhJER4rCm97uKx73k="
http://localhost:3000/api/v1/downloads/chatbots?from_year_month=2023-01&to_year_month=2023-01
```
### 2.Ruby暗号化されたパラメータとシークレットキー
### 参考リンク:https://ruby-doc.org/stdlib-2.4.0/libdoc/openssl/rdoc/OpenSSL/HMAC.html#method-c-digest
### OpenSSL::HMAC
<p>OpenSSL::HMAC を使用すると、ハッシュベースのメッセージ認証コード (HMAC) を計算できます。これは、ハッシュ関数とキーの組み合わせを含むメッセージ認証コード (MAC) の一種です。[HMAC](https://ruby-doc.org/stdlib-2.4.0/libdoc/openssl/rdoc/OpenSSL/HMAC.html)を使用して、メッセージの完全性と信頼性を検証できます。</p>

<p>OpenSSL::HMAC はOpenSSL::Digestと同様のインターフェースを持っています。</p>

### digest(digest, key, data) → aString
<p>認証コードをバイナリ文字列として返します。digestパラメータは 、使用するダイジェスト アルゴリズムを指定します。これは、アルゴリズム名またはOpenSSL::Digestのインスタンスを表す文字列です。</p>
<div><p>Ruby Example:</p></div>

```Ruby
require 'openssl'
require 'base64'

# Define your secret key
key = 'abc'

# Encrypt the data
params = 'from_year_month=2023-01&to_year_month=2023-01'
digest = OpenSSL::HMAC.digest('SHA256', params, key)
encrypted_data = Base64.strict_encode64(digest)
puts encrypted_data

#=> XNZCtOyxmx5L7Eir2r4xP300ODbhJER4rCm97uKx73k=

require 'json'

from_year_month = '2023-01'
to_year_month = '2023-01'
header_name = 'Access-token'
header_value = encrypted_data

url = "http://localhost:3000/api/v1/downloads/chatbots?from_year_month=#{from_year_month}&to_year_month=#{to_year_month}"

response = `curl -H "#{header_name}: #{header_value}" "#{url}"`

puts JSON.parse(response)
```