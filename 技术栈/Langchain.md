
# Langchain
## 环境配置

### 安装conda

conda是一个**包管理**和**环境管理**工具

1. 安装Miniconda（轻量级conda）
2. 配置`PATH`环境环境变量：`安装目录\miniconda3\`，`安装目录\miniconda3\Scripts`，`安装目录\miniconda3\Library\bin`
3. `conda env list`命令列出环境

### 安装虚拟环境

1. `conda create --name 环境名 python=py版本：创建虚拟环境并指定python版本
2. `conda init`：初始化虚拟环境
3. `conda activate 环境名`：进入虚拟环境

### 安装langchain包

优先使用conda install，若conda没有，使用pip install（conda依赖检查更严格）

进入虚拟环境后：
1. `conda install langchain==1.2.12`：安装langchain并指定版本，失败了就用`pip`
2. `conda list`或`pip list`列出已安装包

### 安装相关依赖包

直接使用配置文件配置环境：`pip install -r requirements.txt`

```title:"requirements.txt"
# =========================================================
# LangChain 核心框架
# 作用：LangChain 1.x 主体、核心抽象、社区组件、实验性组件、文本切分器
# =========================================================
langchain==1.2.12
langchain-core==1.2.18
langchain-community==0.4.1
langchain-classic==1.0.2
langchain-text-splitters==1.1.1
langchain-experimental==0.4.1

# =========================================================
# jupyter
# 作用：交互式编程记事本，默认安装最新版即可
# =========================================================
jupyter


# =========================================================
# ollama
# 作用：调用本地大模型
# =========================================================
langchain-ollama==1.0.1
ollama==0.6.2

# =========================================================
# LangGraph / Agent 编排
# 作用：构建 Agent、状态图、多步骤工作流、检查点、PostgreSQL 持久化
# =========================================================
langgraph==1.1.2
langgraph-prebuilt==1.0.8
langgraph-checkpoint==4.0.1
langgraph-checkpoint-postgres==3.0.5
langgraph-sdk==0.3.9


# =========================================================
# MCP / FastMCP 集成
# 作用：构建 MCP Server、连接 MCP 工具、资源、Prompt
# =========================================================
mcp==1.27.0
fastmcp==3.2.4
langchain-mcp-adapters==0.2.1


# =========================================================
# 大模型供应商与 LangChain 适配器
# 作用：接入 OpenAI 协议、DeepSeek、Anthropic、OpenRouter、通义千问、腾讯等模型
# =========================================================
openai==2.26.0
anthropic==0.84.0
langchain-openai==1.1.11
langchain-deepseek==1.0.1
langchain-anthropic==1.3.4
langchain-openrouter==0.1.0
openrouter==0.7.11
dashscope==1.25.6
tencentcloud-sdk-python==3.1.86
PyJWT==2.10.1


# =========================================================
# 搜索工具 / 外部工具集成
# 作用：接入 Tavily 等联网搜索工具
# =========================================================
langchain-tavily==0.2.17


# =========================================================
# Web 服务 / API / SSE
# 作用：MCP HTTP 服务、FastAPI 服务、SSE 流式通信、本地 API 服务
# =========================================================
fastapi==0.135.1
uvicorn==0.46.0
sse-starlette==3.3.4
httpx==0.28.1
httpx-sse==0.4.3
aiohttp==3.12.14
requests==2.32.5
requests-toolbelt==1.0.0
websockets==16.0
watchfiles==1.1.1


# =========================================================
# 配置管理 / 数据校验 / 序列化
# 作用：读取 .env、Pydantic 配置、JSON/YAML、结构化输出
# =========================================================
python-dotenv==1.2.1
pydantic==2.12.5
pydantic-settings==2.12.0
PyYAML==6.0.3
orjson==3.11.7
jsonschema==4.26.0
jsonref==1.1.0
dataclasses-json==0.6.7


# =========================================================
# 日志 / 命令行 / 调试辅助
# 作用：日志输出、CLI、富文本终端输出、重试机制
# =========================================================
loguru==0.7.3
rich==14.3.3
typer==0.24.1
click==8.3.1
tenacity==9.1.4
tqdm==4.67.3
python-dateutil==2.9.0.post0
pytz==2026.2


# =========================================================
# 测试工具
# 作用：单元测试、教程代码验证
# =========================================================
pytest==9.0.3

# =========================================================
# 记忆相关
# 作用：PostgreSQL 检查点、SQL 数据源
# =========================================================
psycopg[binary]==3.3.3
psycopg-pool==3.3.0

# ===========如下注释部分，在RAG章节才需要安装，暂时注释掉==============

# =========================================================
# RAG / 向量数据库 / 数据库连接
# 作用：Milvus 向量库、PostgreSQL 检查点、SQL 数据源
# =========================================================
# langchain-milvus==0.3.3
# pymilvus==2.6.12
# SQLAlchemy==2.0.48


# =========================================================
# Embedding / Tokenizer / 文本处理
# 作用：TokenTextSplitter、SemanticChunker、文本相似度、传统 NLP 处理
# 注意：这里不包含 sentence-transformers，也不包含 torch
# =========================================================
# tiktoken==0.12.0
# numpy==2.4.4
# scipy==1.17.1
# scikit-learn==1.8.0
# nltk==3.9.4
# regex==2026.2.28
# langdetect==1.0.9


# =========================================================
# HuggingFace / Transformers 基础组件
# 作用：本地模型、Tokenizer、部分文档解析模型可能会用到
# 注意：不包含 torch；如果加载本地深度学习模型，请单独安装匹配 CUDA 的 PyTorch
# =========================================================
# transformers==5.3.0
# tokenizers==0.22.2
# huggingface-hub==1.11.0
# safetensors==0.7.0

# =========================================================
# PyTorch的安装--cpu版本
# 作用：Unstructured的依赖
# =========================================================
# torch==2.11.0
# torchvision==0.26.0

# =========================================================
# Unstructured / LangChain Loader 文档解析
# 作用：PDF、Word、PPT、Excel、HTML、Markdown、图片文档等 Loader 支持
# 注意：unstructured-inference 可能依赖本地推理环境，torch/torchvision 请单独安装
# =========================================================
# unstructured==0.20.6
# unstructured-client==0.44.0
# unstructured-inference==1.6.11
# unstructured.pytesseract==0.3.15
# 
# pdfminer.six==20260107
# pdf2image==1.17.0
# pypdf==6.10.2
# pypdfium2==5.8.0
# pikepdf==10.5.1
# pi-heif==1.3.0
# pillow==12.2.0
# opencv-python==4.13.0.92
# onnx==1.21.0
# onnxruntime==1.25.1
# 
# python-docx==1.2.0
# python-pptx==1.0.2
# openpyxl==3.1.5
# xlrd==2.0.2
# xlsxwriter==3.2.9
# pandas==3.0.2
# 
# beautifulsoup4==4.14.3
# html5lib==1.1
# lxml==6.1.0
# Markdown==3.10.2
# jq==1.11.0
# filetype==1.2.0
# python-magic==0.4.27
# python-iso639==2026.4.20
# msoffcrypto-tool==6.0.0
# python-oxmsg==0.0.2
# olefile==0.47
# pypandoc-binary==1.17
```

## 创建LLM对象

Model IO：输入提示（Format），调用模型（Predict），输出解析（Parse）；分别对应`Prompt Template`，`Modle`，`Output Parser`
### 模型提供商

#### 使用API

三个关键参数：api key，base url，model

比如deepseek大预言模型：

可以使用`ChatDeepSeek()`，`ChatOpenAI()`，`init_chat_model()`
##### ChatDeepSeek()

1. 配置环境：
	1. `pip install langchain-openai`
	2. `pip install langchain-deepseek`
	3. `pip install python-dotenv`
2. 配置`.env`文件，在文件中写入：
```
DEEPSEEK_API_KEY=API密钥
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

```python
# from langchain_openai import ChatOpenAI  # openai api规范，兼容用法
from langchain_deepseek import ChatDeepSeek
import os

from dotenv import load_dotenv

# 将.env中的变量加载为环境变量，override=True表示覆写已有的环境变量
load_dotenv(override=True)

# 从环境变量读取配置
# DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
# DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")

# 创建DeepSeek LLM
deepseek_model = ChatDeepSeek(    # langchain会自动读取环境变量并配置参数
	# api_key=DEEPSEEK_API_KEY,
	# api_base=DEEPSEEK_BASE_URL,
	model_name="deepseek-v4-flash",
)
```

##### init_chat_model()

`init_chat_model()`是`Chatxxx()`的**统一接口**

```python
import os
from langchain.chat_models import init_chat_model
from dotenv import load_dotenv

load_dotenv(override=True)

DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")

deepseek_model=init_chat_model(
	# model_provider="deepseek"
	model="deepseek:deepseek-v4-flash",    # 自动加载langchain-deepseek包，调用ChatDeepSeek
	api_key=DEEPSEEK_API_KEY,
	base_url=DEEPSEEK_BASE_URL
)
```

##### 模型配置信息

`print(model.profile)`：查看模型的配置信息
##### 模型初始化参数

以ChatDeepSeek类为例，其参数可以由**自身定义**或 从父类**BaseChatModel**继承

`print(ChatDeepSeek.model_fields.keys())`：查看`ChatDeepSeek`支持的参数列表
###### 参数构成

1. 客户端与连接数
2. 模型推理参数，决定生成的质量和风格
3. langchain框架通用参数
4. 模型特定扩展参数
###### 常用参数

| 参数             | 类型    | 说明                                                                                       | 默认值  |
| -------------- | ----- | ---------------------------------------------------------------------------------------- | ---- |
| model          | str   | 使用的特定提供商的模型名称(必需)。比如：openai:gpt-4o、groq:gemma2-9b-it                                     | 无    |
| model_provider | str   | 模型提供商名称                                                                                  | 无    |
| api_key        | str   | API 密钥。如果不提供，会从环境变量中读取（如 DEEPSEEK_API_KEY ）                                              | None |
| base_url       | str   | 大模型提供商API请求地址。                                                                           | None |
| temperature    | float | 控制输出随机性，范围 0.0-2.0，温度越高输出越随机。<br>- 0.0：最确定性，输出几乎不变<br>- 1.0：平衡创造性和一致性<br>- 2.0：最随机，最有创造性 | 0.7  |
| max_tokens     | int   | 限制模型输出的最大 token 数量                                                                       | None |
| timeout        | float | 超时时间（秒），超时未响应，请求会被取消。                                                                    | None |
| max_retries    | int   | 请求失败（如网络问题、速率限制）时的最大重试次数                                                                 | 6    |

- `model_kwargs`：存放openai compatible支持，但langchain没有列出来的字段
- `extra_body`：存放模型基于openai api协议扩展的字段

## 调用LLM对象

- `invoke()：非流式调用，阻塞
- `stream()`：流式调用，阻塞
- `batch()`：批量处理多个输入，阻塞
- `ainvoke()`，`astream()`，`abatch()`：异步

### invoke()

`response=model.invoke(input,config=None)`
	`config`：动态配置参数
		- `run_name`：为当前运行设置可读名称
		- `tags`：为运行设置标签
		- `callbacks`：设置回调
		- `metadata`：配置用户指定的信息
		- `configurable`：与`init_chat_model`的模型初始化参数一样，但是**单次**调用的设置

#### 输入

##### 单个文本

```python
prompt="hello"
response=model.invoke(prompt)
```

##### 字典列表

列表中可以带**多轮对话**

角色：`system`，`user`，`assistant`（AI的历史回复）

```python
messages = [
	{"role":"system","content":"你是一个专业的数学老师。"},
	{"role":"user","content":"什么是斐波那契数列？"}
]
response = model.invoke(messages)
message.append({"role":"assistant","content":response})
```

##### 消息对象列表

消息类型：`SystemMessage`，`HumanMessage`，`AIMessage`

引入依赖：`from langchain_core.messages import SystemMessage,AIMessage,HumanMessage`

```python
messages = [
	SystemMessage("你是一个专业的数学老师。"),
	HumanMessage("2 + 3 * 2 = ？"),
	AIMessage("8"),
	HumanMessage("我刚才问什么问题了？")
]
response = model.invoke(messages)
```

#### 返回值

`invoke()`返回`AIMessage`对象

```python title:"AIMessage结构"
AIMessage(
	# --- 核心内容 ---
	content='2 + 3 * 2 = **8**', # 模型生成的最终文本答案
	additional_kwargs={
		'refusal': None# 模型拒绝回答的情况（如触碰安全策略），None 表示正常回答
	},

	# --- 响应元数据（API 返回的详细原始数据） ---
	response_metadata={
		'token_usage': {
			'completion_tokens': 15, # 生成回答消耗的 Token 数（输出）
			'prompt_tokens': 16, # 用户输入消耗的 Token 数（输入）
			'total_tokens': 31, # 本次交互总共消耗的 Token
			'completion_tokens_details': {
				'accepted_prediction_tokens': 0, # 预测性生成的 Token 数
				'audio_tokens': 0, # 音频生成消耗（如有）
				'reasoning_tokens': 0,# 推理模型（如 o1）思考过程消耗的 Token
				'rejected_prediction_tokens': 0 # 被拒绝的预测 Token
			},
			'prompt_tokens_details': {
				'audio_tokens': 0, # 输入中的音频 Token 数
				'cached_tokens': 0 # 命中的缓存 Token 数（能省钱/提速）
			},
			# --- 延迟性能监控（单位：毫秒 ms） ---
			'latency_checkpoint': {
				'engine_tbt_ms': 4, # 引擎 Token 间平均间隔时间
				'engine_ttft_ms': 36, # 引擎生成首个 Token 的时间
				'engine_ttlt_ms': 100, # 引擎生成最后一个 Token 的时间
				'pre_inference_ms': 86, # 推理前的预处理耗时(安全审核、Token 化等预处理)
				'service_tbt_ms': 4, # 服务端token与token之间生成的间隔时间，决定了打字机效果是否丝滑。
				'service_ttft_ms': 280, # 服务端接收到请求到输出首字的总时间
				'service_ttlt_ms': 338, # 服务端完成全部输出的总时间
				'total_duration_ms': 259, # 本次请求在系统中记录的总持续时长
				'user_visible_ttft_ms': 194 # 用户看到第一个字跳出来等待的时间
			}
		},
		'model_provider': 'openai', # 模型供应商
		'model_name': 'gpt-5.4-mini-2026-03-17', # 使用的具体模型版本
		'system_fingerprint': None, # 系统指纹，用于追踪模型后端的配置变更
		'id': 'chatcmpl-DgWobsxhDOqzjqVFwbZYKRnovpEiV', #API层面的响应 ID
		'service_tier': 'default', # 服务层级（如按量付费或订阅）
		'finish_reason': 'stop', # 停止原因：stop（自然结束）、length（长度受限）
		'logprobs': None # 对数概率（通常用于分析词汇选择的可能性）
	},

	# --- LangChain 内部标识 ---
	id='lc_run--019e3659-5ee2-7b62-bc8a-741e27374b43-0',  # LangChain 追踪此条运行的唯一 ID

	# --- 工具调用信息 ---
	tool_calls=[], # 正常触发的外部工具调用列表
	invalid_tool_calls=[], # 触发失败或格式错误的工具调用

	# --- 统一消耗元数据（LangChain 标准化后的消耗格式） ---
	usage_metadata={
		'input_tokens': 16, # 输入 Token 数
		'output_tokens': 15, # 输出 Token 数
		'total_tokens': 31, # 总 Token 数
		'input_token_details': {
			'audio': 0,
			'cache_read': 0 # 从缓存中读取的输入数量
		},
		'output_token_details': {
			'audio': 0,
			'reasoning': 0 # 包含在输出中的推理 Token
		}
	}
)
```

可以使用`rich`库的`rprint(response)`美化结果输出
### stream()

```python
for chunk in model.stream("写一首七言律诗，总结大模型的发展"):
print(chunk.text, end="", flush=True) # 逐token输出
```

### batch()

发送一组请求，返回所有结果的**列表**

```python
messages = [
	"你好，你是谁？",
	"2 + 3 * 5 = ?",
	"中国首都在哪里？"
]
responses = model.batch(messages)
for response in responses:
	print(response)
```

`batch_as_completed()`：允许应用收到第一个结果后立即返回而不是等所有结果返回，结果可能**乱序**，相应结果放在**元组**中

### 处理调用失败

```python
try:
	response = model.invoke("Hello")
	print(response.content)
except ValueError as e:
	print(f"配置错误: {e}")
except ConnectionError as e:
	print(f"网络错误: {e}")
except Exception as e:
	print(f"未知错误: {e}")
```

## 消息

大语言模型没有记忆（**无状态**），需要在消息列表中维护**对话历史**

### 结构

- `Role`：消息角色
- `Content`：消息内容
- `Metadata`：元数据，可选，储存额外信息

# Langsmith

Langsmith是用于LLM应用调试，监控，管理的平台

## 环境配置

在`.env`中添加环境变量：
```
# 是否启用Langsmith监控功能
LANGSMITH_TRACING=true

# Langsmith监控WebUI地址
LANGSMITH_ENDPOINT=https://api.smith.LangChain.com

# 创建的API_KEY
LANGSMITH_API_KEY=<YOUR_API_KEY>

# 自定义项目名称，可以在Langsmith WebUI监控页面根据名称查看对应的运行记录
LANGSMITH_PROJECT="pr-clear-harmony-32"
```