# 浏览器端自动抠图资源

本目录随 Gooh 旅行年鉴一起发布，所有推理都在用户浏览器本地完成，图片不会上传到服务器。

- `u2netp.onnx`：U2Netp ONNX，输入 `float32[1,3,320,320]`，使用首个融合输出。来源为 `edgetools/u2netp` 镜像，Apache-2.0。
- `ort.wasm.min.js`、`ort-wasm-simd-threaded.mjs`、`ort-wasm-simd-threaded.wasm`：ONNX Runtime Web 1.31.1，MIT。
- `LICENSE-u2net.txt`、`LICENSE-onnxruntime.txt`：第三方许可证。

校验值：

```text
u2netp.onnx                    309C8469258DDA742793DCE0EBEA8E6DD393174F89934733ECC8B14C76F4DDD8
ort.wasm.min.js                B8A78C408C40DA65FDC8BA0846F7B2948E92A4C6D6B23CC8E4165E428AD95443
ort-wasm-simd-threaded.mjs     30ED0B5CD1182EDE931FEA448AFB567D4DC705EC957AF09F108A2BE5F770DAC3
ort-wasm-simd-threaded.wasm    4B884C203B0FA48D057BE3332C65513FF85AA3C5BDDD6946ACC0FAB7ECDA001D
```
