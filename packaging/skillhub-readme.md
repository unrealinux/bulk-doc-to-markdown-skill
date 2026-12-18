# 批量文档转 Markdown

把 PDF、Word、Excel、PPT、网页和纯文本批量转成干净的 Markdown，整个文件夹一次转完并保留目录结构。引擎是开源的 [microsoft/markitdown](https://github.com/microsoft/markitdown) 0.1.10。

## 适合谁

- 要把一堆资料喂给 AI 的人：论文、合同、财报、课件先转成文本，模型才读得懂
- 做知识库、RAG、笔记归档的人：一个文件夹丢进去，出来一套按原目录结构排好的 `.md`
- 需要把 Excel / PPT 里的表格和幻灯片文字抠出来的人
- 内网、没有外网、没装 Python 的机器（用离线包）

## 不适合谁

- **扫描的 PDF、图片里的文字**：本技能不做 OCR，转出来是空的，先用 `tesseract` 等 OCR 工具
- `.doc` / `.ppt` 老格式：不支持，先另存成 `.docx` / `.pptx`
- 需要改写、生成文档，而不只是读取的场景

## 使用前准备

- Python 3.10+ 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)（按官方安装页装好，`uv --version` 能看到版本）
- 第一次转换需要联网下载转换引擎（约 1-2 分钟，取决于网络），之后走缓存
- 无外网的机器用离线包（自带 Python 和已装好的引擎）

## 怎么用

直接用自然语言说你要转什么即可，比如：

- 「帮我把 ./资料 里所有文档转成 Markdown，保留子目录结构」
- 「把这份 PDF 转成 Markdown 保存成 report.md」
- 「把这个 Excel 的全部工作表提取成 Markdown 表格」

也可以看技术说明 `SKILL.md`。

## 效果示例

（待补：1-2 张真实产出截图）

## 已知局限

- 不做 OCR：扫描件 PDF、图片中的文字转出来为空
- 图片只支持 `.jpg` / `.jpeg` / `.png`，且只读元数据
- 音频默认只出元数据，转文字需要额外的转写后端
- 电子表格输出为 Markdown 表格，不是 CSV
- 单个文件首次转换约 6-9 秒（引擎加载耗时），批量模式只付一次

## 来源与许可

- 上游引擎：microsoft/markitdown，MIT 许可
- 本技能：MIT 许可，与 Microsoft 无隶属关系
