# 文件上传与访问

文件上传与访问由 `Sixnet.IO`（`SixnetFileOptions`、`SixnetFileManager`）、`Sixnet.Web.Utility`（`SixnetWebUploader`、`HttpClientHelper`）与 `Sixnet.Serialization.Json`（`SixnetFileFullPathAttribute`）提供。涉及的命名空间：`Sixnet.IO`、`Sixnet.Web.Utility`、`Sixnet.Serialization.Json`。

## 1. 文件访问配置

### 代码配置

```csharp
options.ConfigureFile(fileOptions =>
{
    fileOptions.Default = new SixnetFileSetting
    {
        AccessRootPaths = new List<string> { "https://files.example.com" },
        UseDateGroupFolder = true,
        Rename = true
    };

    // 按文件对象名（fileObjectName）配置
    fileOptions.Files = new Dictionary<string, SixnetFileSetting>
    {
        ["avatar"] = new SixnetFileSetting
        {
            AccessRootPaths = new List<string> { "https://files.example.com/avatar" }
        }
    };
});
```

`SixnetFileOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `Default` | 默认文件访问设置（`SixnetFileSetting`） |
| `Files` | 按文件对象名配置（`Dictionary<string, SixnetFileSetting>`） |
| `UploadTempFolder` | 上传临时目录 |
| `UploadRootFolder` | 上传根目录 |
| `GetUploadProvider` | 自定义上传 provider 选择 |

`SixnetFileSetting` 配置项：

| 配置项 | 说明 |
|--------|------|
| `AccessRootPaths` | 访问根路径（生成全路径时拼接） |
| `AccessPathSelectionMode` | 根路径选择模式（默认随机） |
| `UseRemoteUpload` | 是否远程上传 |
| `UseDateGroupFolder` | 是否按日期分组目录（默认 `true`） |
| `UploadPath` / `StorePath` | 上传路径 / 存储路径 |
| `UploadToTempFirst` | 是否先存临时目录（默认 `true`） |
| `Rename` | 是否重命名文件（默认 `true`） |

### 配置文件

在 `appsettings.json` 的 `Sixnet:File` 节配置：

```json
{
  "Sixnet": {
    "File": {
      "UploadTempFolder": "temp",
      "UploadRootFolder": "upload",
      "Default": {
        "AccessRootPaths": [ "https://files.example.com" ],
        "UseDateGroupFolder": true
      }
    }
  }
}
```

## 2. 文件上传

### 2.1 手动上传 SixnetFileManager.Upload

```csharp
using Sixnet.IO;

var uploadFile = new SixnetUploadFile
{
    ObjectName = "avatar",
    FileName = "avatar.png",
    Suffix = ".png",
    Content = File.ReadAllBytes("D:/avatar.png")   // 字节数组
};

var result = await SixnetFileManager.UploadAsync(new[] { uploadFile });

if (result.Success)
{
    foreach (var file in result.Files)
    {
        Console.WriteLine($"相对路径: {file.RelativePath}");
        Console.WriteLine($"全路径: {file.FullPath}");
    }
}
```

`SixnetFileManager` 上传相关方法：

| 方法 | 说明 |
|------|------|
| `Upload(IEnumerable<SixnetUploadFile>, Dictionary<string,string>)` | 上传 |
| `Upload(IEnumerable<SixnetUploadFile>, SixnetFileSetting, Dictionary<string,string>)` | 指定文件设置上传 |
| `StoreUploadedFile(SixnetStoreUploadedFileParameter)` / `StoreUploadedFile(Action<...>)` | 存储已上传文件（临时目录 → 正式目录） |

### 2.2 Web 接口上传 SixnetWebUploader

```csharp
public class UploadController
{
    [HttpPost]
    [Route("upload-file")]
    [IgnoreAuthorize]
    public async Task<SixnetResult<List<SixnetUploadFileResult>>> UploadFileAsync(
        [FromForm] SixnetWebUploadParameter request)
    {
        var uploadResult = await SixnetWebUploader.UploadAsync(request).ConfigureAwait(false);
        if (uploadResult?.Success ?? false)
        {
            return SixnetResult<List<SixnetUploadFileResult>>.SuccessResult(uploadResult.Files);
        }
        return SixnetResult<List<SixnetUploadFileResult>>.FailedResult(uploadResult?.Message, uploadResult?.Code);
    }
}
```

`SixnetWebUploader.Upload` / `UploadAsync` 接收 `SixnetWebUploadParameter`（`Items` 为 `List<SixnetWebUploadFile>`，`Content` 为 `IFormFile`）。

## 3. 文件访问（获取全路径）

### 3.1 SixnetFileManager.GetFileAccessPath

```csharp
var fullPath = SixnetFileManager.GetFileAccessPath("avatar", "2026/01/abc.png");
// 根据文件对象名对应的 AccessRootPaths 拼接全路径
```

`SixnetFileManager.GetFileAccessPath` 重载：按文件对象名 / 按 `SixnetFileSetting` / 按配置委托。

### 3.2 HttpClientHelper.GetFullPath

Web 程序中将文件相对路径拼接为完整 URL：

```csharp
using Sixnet.Web.Utility;

// 无 AccessRootPaths 时：协议://主机[:端口] + 虚拟路径 + 相对路径
var fullPath = HttpClientHelper.GetFullPath("upload/abc.png");

// 指定文件对象名（使用其 AccessRootPaths）
var fullPath2 = HttpClientHelper.GetFullPath("2026/01/abc.png", "avatar");
```

### 3.3 SixnetFileFullPathAttribute

在 DTO 属性上标注 `[SixnetFileFullPath]`，JSON 序列化时把相对路径输出为全路径：

```csharp
using Sixnet.Serialization.Json;

public class UserDto
{
    public long Id { get; set; }

    [SixnetFileFullPath("avatar")]   // 指定文件对象名
    public string Avatar { get; set; }   // 相对路径 → 序列化为全路径
}
```
