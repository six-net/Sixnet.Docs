# 常用加密算法

常用加密算法由 `Sixnet.Security.Cryptography` 提供，包括 AES、MD5、RSA 三个 Helper。涉及的命名空间：`Sixnet.Security.Cryptography`。

## 1. 加密配置

只有 RSA 需要配置密钥，AES/MD5 的密钥/盐作为方法参数传入。

### 代码配置

```csharp
using Sixnet.Security.Cryptography;

options.ConfigureRSA(rsaOptions =>
{
    rsaOptions.PublicKey = "<你的公钥>";
    rsaOptions.PrivateKey = "<你的私钥>";
});
```

`SixnetRsaOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `PublicKey` | RSA 公钥 |
| `PrivateKey` | RSA 私钥 |

### 配置文件

在 `appsettings.json` 的 `Sixnet:Rsa` 节配置：

```json
{
  "Sixnet": {
    "Rsa": {
      "PublicKey": "<你的公钥>",
      "PrivateKey": "<你的私钥>"
    }
  }
}
```

## 2. 加密 / 解密

### 2.1 SixnetAesHelper（AES）

```csharp
using Sixnet.Security.Cryptography;

var encrypted = SixnetAesHelper.Encrypt("原文", "密钥");
var decrypted = SixnetAesHelper.Decrypt(encrypted, "密钥");
```

`SixnetAesHelper` 方法签名：

| 方法 | 说明 |
|------|------|
| `Encrypt(value, key, iv, encoding, mode, paddingMode)` | 加密（返回 Base64） |
| `Decrypt(value, key, iv, encoding, mode, paddingMode)` | 解密 |

- `iv` 默认 `~!@#$%^&*()_+123`，`mode` 默认 `ECB`，`paddingMode` 默认 `PKCS7`，编码默认 UTF-8。

### 2.2 SixnetMD5Helper（MD5）

```csharp
using Sixnet.Security.Cryptography;

var hash = SixnetMD5Helper.Encrypt("原文");
var salted = SixnetMD5Helper.Encrypt("原文", "盐");
var hashed = SixnetMD5Helper.Encrypt("原文", 3);   // 多次加密
```

`SixnetMD5Helper` 方法：

| 方法 | 说明 |
|------|------|
| `Encrypt(originalValue, salt = "")` | MD5 哈希（返回小写十六进制） |
| `Encrypt(originalValue, int times)` | 多次 MD5 |

### 2.3 SixnetRSAHelper（RSA）

```csharp
using Sixnet.Security.Cryptography;

// 加密 / 解密
var encrypted = SixnetRSAHelper.Encrypt("原文", publicKey);
var decrypted = SixnetRSAHelper.Decrypt(encrypted, privateKey);

// 签名 / 验签
var sign = SixnetRSAHelper.Sign("原文", privateKey);
var valid = SixnetRSAHelper.Verify("原文", sign, publicKey);
```

`SixnetRSAHelper` 方法：

| 方法 | 说明 |
|------|------|
| `Encrypt(value, publicKey, publicKeyType, encoding, padding)` | 公钥加密 |
| `Decrypt(value, privateKey, privateKeyType, encoding, padding)` | 私钥解密 |
| `Sign(value, privateKey, ...)` | 私钥签名 |
| `Verify(value, sign, publicKey, ...)` | 公钥验签 |

密钥类型枚举：

| 枚举 | 值 | 说明 |
|------|-----|------|
| `RsaPublicKeyType.RSAPublicKey` | 1 | RSAPublicKey 格式公钥 |
| `RsaPublicKeyType.SubjectPublicKey` | 2 | SubjectPublicKeyInfo 格式公钥（默认） |
| `RsaPrivateKeyType.RSAPrivateKey` | 1 | RSAPrivateKey 格式私钥（默认） |
| `RsaPrivateKeyType.Pkcs8PrivateKey` | 2 | PKCS#8 格式私钥 |
