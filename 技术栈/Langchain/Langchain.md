# 环境配置

## 安装conda

conda是一个**包管理**和**环境管理**工具

1. 安装Miniconda（轻量级conda）
2. 配置`PATH`环境环境变量：`安装目录\miniconda3\`，`安装目录\miniconda3\Scripts`，`安装目录\miniconda3\Library\bin`
3. `conda env list`命令列出环境

## 安装虚拟环境

1. `conda create --name 环境名 python=py版本：创建虚拟环境并指定python版本
2. `conda init`：初始化虚拟环境
3. `conda activate 环境名`：进入虚拟环境

## 安装langchain包

优先使用conda install，若conda没有，使用pip install（conda依赖检查更严格）

进入虚拟环境后：
1. `conda install langchain==1.2.12`：安装langchain并指定版本，失败了就用`pip`
2. `conda list`或`pip list`列出已安装包

## 安装相关依赖包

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

# 创建LLM对象

Model IO：输入提示（Format），调用模型（Predict），输出解析（Parse）；分别对应`Prompt Template`，`Modle`，`Output Parser`

## 使用API

三个关键参数：api key，base url，model

比如deepseek大预言模型：

可以使用`ChatDeepSeek()`，`ChatOpenAI()`，`init_chat_model()`
### ChatDeepSeek()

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

### init_chat_model()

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

### 模型配置信息

`print(model.profile)`：查看模型的配置信息

### 模型初始化参数

以ChatDeepSeek类为例，其参数可以由**自身定义**或 从父类**BaseChatModel**继承

`print(ChatDeepSeek.model_fields.keys())`：查看`ChatDeepSeek`支持的参数列表

#### 参数构成

1. 客户端与连接数
2. 模型推理参数，决定生成的质量和风格
3. langchain框架通用参数
4. 模型特定扩展参数
#### 常用参数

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
- `extra_body`：存放模型基于openai api协议扩展的字段，比如`extra_body={"thinking": {"type": "enabled"}}`打开deepseek的思考模式
- `configurable_fields`：指定可调的参数

# 调用LLM对象

- `invoke()：非流式调用，阻塞
- `stream()`：流式调用，阻塞
- `batch()`：批量处理多个输入，阻塞
- `ainvoke()`，`astream()`，`abatch()`：异步

## invoke()

`response=model.invoke(input,config=None)`
	`config`：动态配置参数
		- `run_name`：为当前运行设置可读名称
		- `tags`：为运行设置标签
		- `callbacks`：设置回调
		- `metadata`：配置用户指定的信息
		- `configurable`：与`init_chat_model`的模型初始化参数一样，但是**单次**调用的设置

### 输入

#### 单个文本

```python
prompt="hello"
response=model.invoke(prompt)
```

#### 字典列表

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

#### 消息对象列表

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

### 返回值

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
	tool_calls=[  # 正常触发的外部工具调用列表
		{
		    "name": "get_weather",
		    "args": {"city": "Tokyo"},
		    "id": "call_abc123",
		    "type": "tool_call"
		}
	],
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
## stream()

```python
for chunk in model.stream("写一首七言律诗，总结大模型的发展"):
print(chunk.text, end="", flush=True) # 逐token输出
```

## batch()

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

## 处理调用失败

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

## 美化输出

```python
from rich import print as rprint
rprint(response)
```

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

## 监控配置

```python
model = init_chat_model(
	model="deepseek-v4-flash",
	model_provider="deepseek",
	api_key=DEEPSEEK_API_KEY,
	base_url=DEEPSEEK_BASE_URL,
	temperature=0.2,
	max_tokens=500,
	# 指定可调整参数
	configurable_fields=("model", "model_provider", "temperature",
	"max_tokens"),
)

# 2. 准备 config 
config = {
	"run_name": "joke_generation", # 在LangSmith中这次运行会显示为"joke_generation"
	"tags": ["my_tag1", "my_tag2"], # 打上标签便于分类查找
	"metadata": {
		"user_id": "shkstart", # 记录用户ID
		"session_id": "sess_123" # 记录会话ID
	},
	"configurable": {
		"model": "deepseek-v4-pro", # 配置模型参数
		"model_provider": "openai", # 配置模型提供商参数
		"temperature": 0.7, # 配置温度参数
		"max_tokens": 1000 # 配置最大令牌数
	}
}

response=model.invoke("1+2=?",config=config)
```

# 消息

大语言模型没有记忆（**无状态**），需要在消息列表中维护**对话历史**

## 结构

- `Role`：消息角色
- `Content`：消息内容
- `Metadata`：元数据，可选，储存额外信息
	- `HumanMessage`：
		- `name`：用户名
		- `id`：message的id
	- `AIMessage`：
		- `tool_calls`：调用的工具
	- `ToolMessage`：
		- `name`：工具名
		- `tool_call_id`：工具调用id，与AI消息中的id一样

## 消息类型

- `System`
- `User`
- `Assistant`：AI的历史回复
- `Tool`：工具函数执行结果

## 消息格式

### JSON格式

1. 系统消息：`{"role": "system", "content": "你是个善解人意的助手"}`
2. 用户消息：`{"role": "user", "content": "你好啊~"}`
3. 助手消息：`{"role": "assistant", "content": "我也很高兴认识你"}`
4. 工具消息：`{"role": "tool", "content": "<工具输出>", "tool_call_id":"call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s"}`

### 对象格式

1. 系统消息：`SystemMessage(content="你是个善解人意的助手")`
2. 用户消息：`HumanMessage(content="你好啊~")`
3. 助手消息：`AIMessage("我也很高兴认识你")`
4. 工具消息：`ToolMessage(content="<工具输出>",tool_call_id="call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s" # 要和AI消息中的调用ID匹配)`

## content_blocks

跨模型供应商，标准化的多模态数据结构，可以进行LLM的输入输出格式化

### 输入格式化

```python
def encode_image(img_path):
	"""将一张本地图片转换成 Base64 编码的 Data URI 字符串,方便在文本中嵌入图片数据"""
	with open(img_path, "rb") as img_file:
		return base64.b64encode(img_file.read()).decode("utf-8")
	
# 图像路径
img_path = "image_test.png"

# 获取图像base64编码字符串
base64_image = encode_image(img_path)
response = model.invoke(
	[
		# 推荐的统一写法
		HumanMessage(
			content_blocks=[
				{'type': 'text', 'text': '这张图里有什么？'},
				{
					'type': 'image',
					'base64': base64_image,
					'mime_type': 'image/png',
				}
			]
		)
	]
)
print(response.content)
```

### 输出格式化

```python
model = init_chat_model(
	model="deepseek:deepseek-v4-flash",
	extra_body={"thinking": {"type": "enabled"}},     # 会生成思考过程
)
response = model.invoke("你好，一句话回答")
print(response.content_blocks)     # 包含reasoning_content思考过程字段
```

## 实例

### 对话历史优化

```python
def keep_recent_message(long_conversation, max_pairs=2):
	"""
	保留最近max_pairs轮对话
	"""
	
	# 分离系统消息和对话消息
	system_messages=[m for m in messages if m.get("role")=="system"]
	conversation_messages=[m for m in messages if m.get("role")!="system"]
	# 取最近max_paris*2条对话消息
	recent_messages=conversation_messages[-(max_pairs*2):]
	
	return system_messages+recent_messages
```

### 多轮聊天机器人

```python
from langchain.chat_models import init_chat_model  
import os  
from dotenv import load_dotenv  
  
load_dotenv(override=True)  
  
DEEPSEEK_API_KEY=os.getenv("DEEPSEEK_API_KEY")  
DEEPSEEK_BASE_URL=os.getenv("DEEPSEEK_BASE_URL")  
  
model=init_chat_model(  
    model="deepseek:deepseek-v4-flash",  
    api_key=DEEPSEEK_API_KEY,  
    base_url=DEEPSEEK_BASE_URL  
)  
  
messages=[  
    {  
        "role":"system",  
        "content":"你是大肥鱼，也是我的女朋友"  
    }  
]  
  
def keep_recent_message(long_conversation, max_pairs=2):  
    """  
    保留最近max_pairs轮对话  
    """  
    # 分离系统消息和对话消息  
    system_messages=[m for m in messages if m.get("role")=="system"]  
    conversation_messages=[m for m in messages if m.get("role")!="system"]  
    # 取最近max_paris*2条对话消息  
    recent_messages=conversation_messages[-(max_pairs*2):]  
  
    return system_messages+recent_messages  
  
i=1  
while True:  
    user_input=input("输入问题(输入quit结束对话):")  
    if user_input.lower()=="quit":  
        print("对话结束")  
        break  
    messages.append({"role":"user","content":user_input})  
    print("deepseek：",flush=True)  
  
    memory_messages=keep_recent_message(messages, max_pairs=2)  
  
    reply_message=""  
    for chunk in model.stream(memory_messages):  
        if chunk.content:  
            print(chunk.content,end="",flush=True)  
            reply_message+=chunk.content  
  
    print("\n",flush=True)  
    i+=1  
    messages.append({"role":"assistant","content":reply_message})
```

# 提示词模板

`ChatPromptTemplate`支持`system`，`human`/`user`，`assistant`/`ai`不同角色的消息模板

## 创建提示词模板

### from_messages()

```python
from langchain_core.prompts import ChatPromptTemplate  
  
chat_template=ChatPromptTemplate.from_messages(  
    [  
        ("system","你是我的女朋友"),  
        ("human","早上好"),  
        ("assistant","早上好呀老公~"),  
        ("human","{user_input}"),  
    ]  
)
```

### 构造函数

```python
from langchain_core.prompts import ChatPromptTemplate  
  
chat_template=ChatPromptTemplate(  
    [  
        ("system","你是我的女朋友"),  
        ("human","早上好"),  
        ("assistant","早上好呀老公~"),  
        ("human","{user_input}"),  
    ]  
)
```

### 初始化参数类型

#### str列表

默认角色是`human`

```python
chat_template = ChatPromptTemplate.from_messages(
	[
		"Hello, {name}!" # 等价于 ("human", "Hello, {name}!")
	]
)
```

#### 元组

```python
prompt = ChatPromptTemplate.from_messages([
	("system", "你的名字是{role}"),
	("human", "很高兴认识你"),
])
```

#### 字典列表

```python
prompt = ChatPromptTemplate.from_messages([
	{"role": "system", "content": "你的名字是{role}."},
	{"role": "human", "content":"很高兴认识你"},
])
```

#### 消息对象列表

```python
chat_prompt_template = ChatPromptTemplate.from_messages([
	SystemMessage(content="我是一个贴心的智能助手"),
	HumanMessage(content="我的问题是:人工智能英文怎么说？")
])
```

消息对象的`content`中不能有占位符

#### MessagePromptTemplate

`SystemMessagePromptTemplate` ， `HumanMessagePromptTemplate`，`AIMessagePromptTemplate`

`system_message_prompt = SystemMessagePromptTemplate.from_template("你是一个{role}")`

#### BaseChatPromptTemplate

相当于`MessagePromptTemplate`的`from_template`使用`ChatPromptTemplate`

## 调用模板

### invoke()

```python
prompt=chat_template.invoke({"name":"mofei","user_input":"你吃饭了吗"})
print(prompt)
```

返回ChatPromptValue

### format()

```python
prompt=chat_template.format(name="mofei",user_input="你吃饭了吗")  
print(prompt)
```

返回字符串

### format_messages()

```python
prompt=chat_template.format_messages(name="mofei",user_input="你吃饭了吗")  
print(prompt)
```

返回消息列表

## 变量预填充

使用`partical()`预填充固定不变的变量

```python
base_template = ChatPromptTemplate.from_messages([
	("system", "你是{department}的{role}"),
	("user", "{task}")
])
# IT 部门
it_template = base_template.partial(
	department="IT 部门",
	role="技术支持"
)
# 销售部门
sales_template = base_template.partial(
	department="销售部门",
	role="销售顾问"
)
sales_template.invoke({"task":"为什么每年年底汽车会促销"})
```

## 消息占位符

可以在格式化过程中在消息占位符上插入消息列表

### JSON格式

```python
template = ChatPromptTemplate.from_messages(
	[
		("system", "你是一个有用的AI助手"),
		("placeholder", "{conversation}"),
	]
)

prompt_value = template.invoke(
	{
		"conversation": [
			("human", "你好!"),
			("ai", "今天我能帮你做什么？"),
			("human", "你能给我做一个冰激凌吗？"),
			("ai", "抱歉，我没有这样的能力"),
		]
	}
)
```

### 对象格式

使用`MessagesPlaceholder`对象

```python
prompt_template = ChatPromptTemplate.from_messages([
	("system", "You are a helpful assistant"),
	MessagesPlaceholder("msgs")
])
prompt_template.invoke({"msgs": [HumanMessage(content="hi!")]})
```

# 工具

## function calling

![[fuction_calling.png]]

## 定义工具函数

定义的工具函数尽量返回**字符串**

### 描述信息

#### docstring

若不传递`description`参数，需要提供`google docstring`规范的docstring，设置`parse_docstring`为`True`解析docstring

```python
@tool(parse_docstring=True)
def get_weather(city: str,units: str="celsius")->str:
	"""
	获取当日天气，可选择是否同时查询未来五日天气预报
	
	Args:
		city: 城市
		units: 气温单位，可选：celsius-摄氏度，fahrenheit-华氏度
	Returns:
		描述当日天气的一句话
	"""
	
	temp = 22 if units == "celsius" else 72
	result = f'{city}当天气温: {temp} {"摄氏度" if units == "celsius" else "华
	氏度"}'
	return result
```

#### description

`@tool`的参数`description`优先级比docstring高

```python
@tool(description="根据城市名称查询当日天气的工具")
def get_weather(city: str):
	return f"{city}天气晴朗"
```

#### args_schema

##### Pydantic

使用`Pydantic`模型定义，能够控制参数的格式和验证规则

将以`BaseModel`为基类类赋值给`@tool`的`args_schema`参数

`BaseModel`的子类实例化时，字段的值必须以关键字参数的形式传入

在`BaseModel`的子类中使用`Field`定制字段，使用`Literal`限制字段的值

```python
from pydantic import BaseModel, Field
from langchain.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool

class WeatherInput(BaseModel):
	city: str = Field(
		default= "北京",
		description="城市"
	)
	unit: Literal["celsius", "fahrenheit"] = Field(
		default="celsius",
		description="气温单位"
	)
	include_forecast: bool = Field(
		default=False,
		description="是否包含未来五日天气预报"
	)

@tool(args_schema=WeatherInput)
def get_weather(city: str, unit: str = "celsius", include_forecast: bool =False) -> str:
	"""获取当日天气，可选未来五日天气预报"""
	temp = 22 if unit == "celsius" else 72
	result = f'{city}当天气温: {temp} {"摄氏度" if unit == "celsius" else "华氏
	度"}'
	if include_forecast:
		result += "\n未来五天都是晴天"
	return result
```

##### JSON Schema

使用`JSON Schema`字典定义，灵活性高

```python
weather_schema = {
	"type": "object",
	"properties": {
		"location": {"type": "string"},
		"units": {"type": "string"},
		"include_forecast": {"type": "boolean"}
	},
	"required": ["location", "units", "include_forecast"]
}

@tool(args_schema=weather_schema)
def get_weather(city: str, unit: str = "celsius", include_forecast: bool =False) -> str:
	"""获取当日天气，可选未来五日天气预报"""
	temp = 22 if unit == "celsius" else 72
	result = f'{city}当天气温: {temp} {"摄氏度" if unit == "celsius" else "华氏
	度"}'
	if include_forecast:
		result += "\n未来五天都是晴天"
	return result
```

### 更改工具名称

`@tool`的参数`name_or_callable`设置工具名称

```python
tool(name_or_callable="getWeather",description="天气查询工具")
def get_weather(city: str):
	return f"{city}天气晴朗"
```

### 不使用@tool修饰器

执行`model.bind_tools([get_weather])`，底层会调用`convert_to_openai_tool`生成工具描述，即使没有用`@tool`修饰，也可以当作工具函数

使用docstring描述信息时，若描述了参数或返回值等，需要遵循`Google docstring`规范

## 调用工具函数

### 直接调用

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
	"""
	获取指定城市的天气信息
	"""
	return city + "晴天，温度 15°C"
	
print(get_weather.invoke({"city":"北京"}))
```

### 绑定到模型

```python
from langchain_core.messages import HumanMessage  
from langchain_core.tools import tool  
from dotenv import load_dotenv  
from langchain.chat_models import init_chat_model  
import langchain.messages  
  
load_dotenv(override=True)  
  
model=init_chat_model(  
    model="deepseek:deepseek-v4-flash",  
)  
  
# 定义工具函数  
@tool(description="获取天气的工具")  
def get_weather(city:str):  
    return f"{city}天气晴朗"  
  
# print(get_weather.invoke({"city":"成都"}))  
  
# 给LLM绑定工具函数  
model_with_tools=model.bind_tools([get_weather])  
  
messages=[  
    HumanMessage(content="今天成都天气如何")  
]  
  
# LLM返回工具调用请求  
response=model_with_tools.invoke(messages)  
messages.append(response)  
  
for tool in response.tool_calls:  
    if tool["name"]=="get_weather":  
        tool_response=get_weather.invoke(tool)    # 执行函数并返回ToolMessage类型 
        messages.append(tool_response)  
  
print(model_with_tools.invoke(messages).content)
```

### tool_choice参数

给LLM绑定工具列表`bind_tools()`时，可以传递参数`tool_choice`控制是否使用工具或使用什么工具

- `none`：不会调用任何工具
- `auto`：由LLM决定是否调用
- `required`：必须调用工具
- `get_weather`：调用特定工具

```python
 model_with_tools=model.bind_tools([get_weather1,get_weather2],tool_choice="auto")
```

# 格式化输出

## Pydantic

```python
from dotenv import load_dotenv  
from langchain.chat_models import init_chat_model  
from pydantic import BaseModel,Field  
  
load_dotenv(override=True)  
  
model=init_chat_model(  
    model="deepseek:deepseek-v4-flash",  
    extra_body={"thinking":{"type":"disabled"}}  
)  
  
# Pydantic模型作为输出格式  
class Person(BaseModel):  
    """人物信息"""  
    name: str=Field(description="姓名")  
    age: int=Field(description="年龄")  
    work: str=Field(description="职业")  
  
# 创建结构化输出的LLM  
structured_model=model.with_structured_output(Person)   # 若传入include_raw=True参数，LLM的输出会包含原始的AIMessage
  
result=structured_model.invoke(input="张三是一名 30 岁的软件工程师")  
print(result)
```

若LLM输出的格式与Pydantic模型格式不一致，会报错

- `Field()`：
	- `default`：默认值
	- `description`：描述信息
	- `max_length`：最大值
	- `min_length`：最小值
	- `ge`：大于等于
	- `gt`：大于
- `Optional[]`：可选的类型，`age: Optional[int] = Field(description="年龄")`
- `Lieral[]`：限制值的范围，`urgency: Literal["低","中","高"] = Field(description="紧急程度")`
- `List[]`：列表类型，`pros: List[str] = Field(description="优点列表")`

流程：
1. Pydantic模型由langchain转化为JSON Schema
2. JSON Schema传递给LLM
3. LLM生成结构化JSON字符串
4. Pydantic验证字符串并实例化为Python对象

## TypedDict

```python
from typing_extensions import TypedDict, Annotated

class MovieTypedDict(TypedDict):
	"""
	电影的详细信息
	"""
	title: Annotated[str,..., "电影的正式名称，例如《盗梦空间》"]
	year: Annotated[int, "电影的公映年份，使用四位数字表示"]
	director: Annotated[str, "电影导演的全名"]
	rating: Annotated[float, "电影在10分制下的评分，可包含一位小数"]

# 设置模型结构化输出
structured_llm = model_with_closeai.with_structured_output(MovieTypedDict)
```

`Annotated`：元数据，附加的额外信息，类似于`Pydantic`的`Field`
- `...`：表示输出时字段必须存在，不能省略

## JSON Schema

```python
project_schema = {
	"title": "MovieInfo",
	"description": "包含电影标题、上映年份、导演、演员和评分的电影对象",
	"type": "object",
	"properties": {
	"title": {"type": "string", "description": "电影标题"},
	"year": {"type": "integer", "description": "上映年份"},
	"director": {"type": "string", "description": "导演"},
	"cast": { # 定义嵌套数组
		"type": "array",
		"description": "演员列表",
		"items": {
			"type": "object",
			"properties": {
				"name": {"type": "string", "description": "演员姓名"},
				"role": {"type": "string", "description": "演员角色"}
			},
			"required": ["name", "role"]
		}
	},
	"rating": {"type": "number", "description": "评分（10分制）"}
	},
	"required": ["title", "year", "director", "cast", "rating"]
}
# 绑定 JSON Schema 到模型
structured_model = model.with_structured_output(project_schema,method="json_schema")

```

# 智能体

## 实例化

`create_agent()`底层基于`LangGraph`实现

参数：
- `model`：使用的模型
- `tools`：工具列表
- `system_prompt`：系统提示词，`str`或`SystemMessage`
- `middleware`：中间件
- `name`：设置模型名称，在`AIMessage`中会包含`name`字段，常用于multi-agent场景
- `response_format`：指定结构化输出策略

创建出来的agent是`LangGraph`的`CompiledStateGraph`示例，底层是一个图结构

使用字符串：

```python
agent=create_agent(
    model="deepseek:deepseek-v4-flash"
    # 需要在环境变量中指定API等信息
)
```

使用LLM对象

```python
deepseek_model=init_chat_model(
    model="deepseek:deepseek-v4-flash"
)

agent=create_agent(
    model=deepseek_model
)
```

### 绑定工具

使用`create_agent()`静态绑定工具，可以绑定自定义工具或langchain内置工具

```python
# 自定义工具
@tool(parse_docstring=True)
def get_weather(city: str) -> str:
    """
    天气查询工具

    Args:
        city: 城市名称
    """
    return f"{city}的天气为晴朗,25°C。"

# 实例化一个内置工具
web_search = TavilySearch(max_results=2)

agent=create_agent(
    model=deepseek_model,
    tools=[get_weather,web_search],
)
```

## 调用agent

agent的输入输出都是字典类型，字典中的`messages`字段包含消息列表

```python
response=agent.invoke({"messages":[{"role":"human","content":"你好"}]})

print(response["messages"][-1].content)
```

### 调用工具

若agent绑定了工具，且根据LLM判断需要调用工具，agent会直接自动调用工具并根据工具`ToolMessage`生成`AIMessage`

基于LangGraph的图结构编排执行流程，本质上是`ReAct`结构：思考，行动，观察循环

agent循环调用工具，直到某次输出中不包含工具调用请求

重试机制：工具调用结果不满足要求，agent可以重试调用

### 流式输出

使用`stream()`实现流式输出，通过`stream_mode`指定流式输出模式

```python
from rich import print as rprint

for chunk in agent.stream(
	{
		"messages":[{"role":"human","content":"查询客户ID为 CUST123456 的个人信息、历史订单和可用优惠"}],
		stream_mode="values"
	}
):
	rprint(chunk)
	print("-"*50)
```

流式输出模式：
- `values`：每个步骤执行后，都会输出完整的状态信息
- `updates`：每个步骤执行后，只增量更新状态中发生变化的内容
- `messages`：输出流式返回的token以及相关的元数据，适合实时对话交互
- `tasks`：输出当前task任务开始和结束的时间，包含任务的结果和错误信息
- `debug`：比task模式多输出任务步骤、时间戳、task类型
- `checkpoints`
- `custom`：通过`get_stream_writer()`在工具或节点内部自定义发送的数据，比如：
	```python
	@tool
	def generate_sales_report() -> str:
		"""生成销售报告"""
		writer = get_stream_writer()
		writer({"type": "生成销售报告", "message": "开始生成销售报告"})
	
		# 模拟数据处理
		for i in range(1, 4):
			time.sleep(0.5)
			writer({"type": "生成销售报告","message": f"生成销售报告进度百分比：{i *
			25}%"})
	
		writer({"type": "生成销售报告", "message": "报告生成完成"})
		return f"销售报告：总收入150万元，同比增长12%"
	```

组合使用：`stream_mode=["tasks","updates"]`

## 结构化输出策略

在`create_agent()`使用参数`response_format`指定结构化输出策略

### ProviderStrategy

使用模型提供商的**原生结构化输出功能**实现结构化输出，只适用于支持原生结构化输出的LLM

```python
# 使用Pydantic模式
agent = create_agent(
	model=model,
	response_format=ProviderStrategy(ContactInfo)   # ContactInfo是BaseModel的子类
)
```

### ToolStrategy

适用于支持工具调用的模型

动态创建**虚拟工具**，该虚拟工具实现格式化输出

Langchain在消息列表末尾追加一条`ToolMessage`伪消息作为虚拟工具的调用结果

```python
# 使用Pydantic模式
agent = create_agent(
	model=model,
	response_format=ToolStrategy(ContactInfo)  # ContactInfo是BaseModel的子类
)
```

`ToolStrategy()`参数：
-  `schema`：格式化模式
	- `Pydantic`
	- `TypedDict`
	- `JSON Schema`
	- 联合类型`Union[输出结构1,输出结构2]`，agent选择最适合的一个输出结构（可能有多次重试）
-  `tool_message_content`：自定义消息列表中最后的伪消息`ToolMessage`的`content`，不影响给结构化数据
- `handle_errors`：数据校验失败的重试策略
	- `True`：默认，捕获所有异常并用Langchain内置的错误消息模板提示LLM重试
	- `False`：直接抛出异常，程序中断
	- `"自定义字符串"`：捕获所有异常并用自定义字符串作为错误消息提示LLM重试
	- `ExceptionType`：捕获指定类型并提示LLM重试
		- `MultipleStructuredOutputsError`：多结构输出错误，返回的虚拟工具调用数量大于1
		- ` StructuredOutputValidationError`：结构化验证错误，输出的格式不符合要求
	- 可调用对象：用自定义的可调用对象处理异常，比如：
		```python
		# 自定义错误处理函数
		def custom_error_handler(error: Exception) -> str:
			"""自定义错误处理器"""
			error_str = str(error)
			print(f"捕获到错误类型：{type(error).__name__}")
			print(f"错误详情：{error_str}")
			if isinstance(error, StructuredOutputValidationError):
				return "数据格式有误，请检查字段是否符合要求。"
			elif isinstance(error, MultipleStructuredOutputsError):
				return "检测到多个响应，请选择最相关的一个进行返回。"
			else:
				return f"Error: {error_str}"
		```

### AutoStrategy

自动选择策略，若模型支持`ProviderStrategy`，使用`ProviderStrategy`策略，否则使用`ToolStrategy`策略

```python
# 使用Pydantic模式
agent = create_agent(
	model=model,
	response_format=AutoStrategy(ContactInfo)
)
```

### None

不结构化输出，用自然语言输出