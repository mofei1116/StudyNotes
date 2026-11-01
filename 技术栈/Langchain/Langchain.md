# 环境配置

## 安装conda

conda是一个**包管理**和**环境管理**工具

1. 安装Miniconda（轻量级conda）
2. 配置`PATH`环境环境变量：`安装目录\miniconda3\`，`安装目录\miniconda3\Scripts`，`安装目录\miniconda3\Library\bin`
3. `conda env list`命令列出环境

## 安装虚拟环境

1. `conda create --name 环境名 python=py版本`：创建虚拟环境并指定python版本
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


# =========================================================
# RAG / 向量数据库 / 数据库连接
# 作用：Milvus 向量库、PostgreSQL 检查点、SQL 数据源
# =========================================================
langchain-milvus==0.3.3
pymilvus==2.6.12
SQLAlchemy==2.0.48


# =========================================================
# Embedding / Tokenizer / 文本处理
# 作用：TokenTextSplitter、SemanticChunker、文本相似度、传统 NLP 处理
# 注意：这里不包含 sentence-transformers，也不包含 torch
# =========================================================
tiktoken==0.12.0
numpy==2.4.4
scipy==1.17.1
scikit-learn==1.8.0
nltk==3.9.4
regex==2026.2.28
langdetect==1.0.9


# =========================================================
# HuggingFace / Transformers 基础组件
# 作用：本地模型、Tokenizer、部分文档解析模型可能会用到
# 注意：不包含 torch；如果加载本地深度学习模型，请单独安装匹配 CUDA 的 PyTorch
# =========================================================
transformers==5.3.0
tokenizers==0.22.2
huggingface-hub==1.11.0
safetensors==0.7.0


# =========================================================
# PyTorch的安装--cpu版本
# 作用：Unstructured的依赖
# =========================================================
torch==2.11.0
torchvision==0.26.0

# =========================================================
# Unstructured / LangChain Loader 文档解析
# 作用：PDF、Word、PPT、Excel、HTML、Markdown、图片文档等 Loader 支持
# 注意：unstructured-inference 可能依赖本地推理环境，torch/torchvision 请单独安装
# =========================================================
unstructured==0.20.6
unstructured-client==0.44.0
unstructured-inference==1.6.11
unstructured.pytesseract==0.3.15

pdfminer.six==20260107
pdf2image==1.17.0
pypdf==6.10.2
pypdfium2==5.8.0
pikepdf==10.5.1
pi-heif==1.3.0
pillow==12.2.0
opencv-python==4.13.0.92
onnx==1.21.0
onnxruntime==1.25.1

python-docx==1.2.0
python-pptx==1.0.2
openpyxl==3.1.5
xlrd==2.0.2
xlsxwriter==3.2.9
pandas==3.0.2

beautifulsoup4==4.14.3
html5lib==1.1
lxml==6.1.0
Markdown==3.10.2
jq==1.11.0
filetype==1.2.0
python-magic==0.4.27
python-iso639==2026.4.20
msoffcrypto-tool==6.0.0
python-oxmsg==0.0.2
olefile==0.47
pypandoc-binary==1.17


```

# LLM对象

## 创建LLM对象

Model IO：输入提示（Format），调用模型（Predict），输出解析（Parse）；分别对应`Prompt Template`，`Modle`，`Output Parser`

### 使用API

三个关键参数：api key，base url，model

比如deepseek大预言模型：

可以使用`ChatDeepSeek()`，`ChatOpenAI()`，`init_chat_model()`
#### ChatDeepSeek()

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

#### init_chat_model()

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

#### 模型配置信息

`print(model.profile)`：查看模型的配置信息

#### 模型初始化参数

以ChatDeepSeek类为例，其参数可以由**自身定义**或 从父类**BaseChatModel**继承

`print(ChatDeepSeek.model_fields.keys())`：查看`ChatDeepSeek`支持的参数列表

##### 参数构成

1. 客户端与连接数
2. 模型推理参数，决定生成的质量和风格
3. langchain框架通用参数
4. 模型特定扩展参数
##### 常用参数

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

### 美化输出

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

# 中间件

钩子函数（Hook）：流程中某个时机被框架或系统自动调用的扩展函数

中间件（MIddleware）就是agent执行过程中的钩子函数，不是agent的核心业务，但会影响agent的执行

包括自定义中间件，Langchain内置中间件

多个中间件组合使用，按中间件列表中的顺序执行：`before_*`按照列表顺序，`after_*`顺序相反，`wrap_*`按照列表顺序

## 使用

```python
# 内置中间件SummarizationMiddleware的使用
model=init_chat_model(
	model="deepseek:deepseek-v4-pro"
	profile={"max_input_tokens":128_000}
)

messages = [
	SystemMessage("你是个非常友好的AI助手"),
	HumanMessage("你好啊，我是老王，你是谁？"),
	AIMessage("你好老王，我是小王"),
	HumanMessage("好的小王，很高兴认识你"),
	AIMessage("你高兴得太早了"),
	HumanMessage("呵呵，你什么意思")
]

agent = create_agent(
	model="deepseek-v4-flash",
	middleware=[
		SummarizationMiddleware(
			model=model,
			trigger=[
				("tokens", 100),
				("messages", 6),
				("fraction", 0.001)
			],
			keep=("messages", 2)
		)
	]
)

response = agent.invoke({
	"messages": messages
})

for msg in response["messages"]:
	msg.pretty_print()
```

## 内嵌中间件

- `SummarizationMiddleware`：当对话历史过长或接近 Token 上限时，自动总结并压缩历史消息。
- `HumanInTheLoopMiddleware`：在指定工具调用前暂停执行，等待人工审批、修改或拒绝。
- `ToolRetryMiddleware`：工具调用失败时，按照配置的重试策略自动重试。
- `ModelRetryMiddleware`：大模型调用失败时，按照配置的重试策略自动重试。
- `ModelFallbackMiddleware`：主模型调用失败时，自动切换到备用模型。
- `ModelCallLimitMiddleware`：限制 Agent 的模型调用次数，防止调用过多。
- `ToolCallLimitMiddleware`：限制工具的调用次数，可设置单次运行或整个会话的调用上限。
- `ToolErrorMiddleware`：捕获工具执行异常，将错误信息转换为模型可处理的消息。
- `PIIMiddleware`：检测并处理个人身份信息，例如邮箱、电话号码等，支持屏蔽、脱敏或拦截。
- `TodoListMiddleware`：为 Agent 提供待办事项管理能力，帮助规划任务和跟踪进度。
- `LLMToolSelectorMiddleware`：利用大模型提前筛选当前任务相关的工具，减少可选工具数量。
- `ProviderToolSearchMiddleware`：通过模型提供商的服务端工具搜索机制，按需发现和加载工具。
- `ContextEditingMiddleware`：清理或编辑历史工具调用结果，减少上下文占用。
- `LLMToolEmulator`：使用大模型模拟工具执行结果，便于测试 Agent 的工具调用流程。
- `FilesystemFileSearchMiddleware`：为 Agent 提供文件系统搜索能力，例如使用 Glob 查找文件、使用 Grep 搜索内容。
- `ShellToolMiddleware`：为 Agent 提供 Shell 命令执行能力。
- `FilesystemMiddleware`：为 Agent 提供文件读写、编辑和目录查询能力，可用于管理上下文与记忆。
- `SubAgentMiddleware`：为 Agent 提供调用子 Agent 的能力，将复杂任务拆分给其他智能体。

## 自定义中间件

主流程预留了插槽，可以挂上自定义的钩子函数

![[hooks.jpg]]

### hook分类

- Node-style hooks：
	- `before_agent`
	- `before_model`：消息修剪，PII脱敏，输入验证，条件路由
	- `after_model`：输出验证，格式化响应，统计信息，状态更新
	- `after_agent`
- Wrap-style hooks：
	- `wrap_model_call`：用于拦截、重试、缓存模型调用
	- `wrap_tool_call`：用于监控、重试、修改工具执行

### Node-style hooks

#### 装饰器实现

底层会构造一个`AgentMiddleware`子类实例

```python
# 1. 定义 before_model 钩子
@before_model
def before_model_middleware(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
	state["messages"][-1].content += " -> before_model <- "
	return None

# 2. 定义 after_model 钩子
@after_model
def after_model_middleware(state: AgentState, runtime: Runtime) -> dict[str,
Any] | None:
	state["messages"][-1].content += " -> after_model <- "
	return None

# 3. 定义 before_agent 钩子
@before_agent
def before_agent_middleware(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
	state["messages"][-1].content += " -> before_agent <- "
	return None

# 4. 定义 after_agent 钩子
@after_agent
def after_agent_middleware(state: AgentState, runtime: Runtime) -> None:
	state["messages"][-1].content += " -> after_agent <- "
	return None
	
agent=create_agent(
	model="deepseek:deepseek-v4-pro",
	middleware=[
		before_model_middleware,
		after_model_middleware,
		before_agent_middleware,
		after_agent_middleware,
	]
)
```

#### 类实现

必须继承`AgentMiddleware`，类方法的函数名固定，将实例化的对象放进`middleware`参数的列表中

```python
class MyMiddleware(AgentMiddleware):
	def __init__(self):
		super().__init__()

	def before_model(self, state: AgentState, runtime: Runtime) -> dict[str,Any] | None:
		state["messages"][-1].content += " -> before_model <- "
		return None

	def after_model(self, state: AgentState, runtime: Runtime) -> dict[str,Any] | None:
		state["messages"][-1].content += " -> after_model <- "
		return None

	def before_agent(self, state: AgentState, runtime: Runtime) -> dict[str,Any] | None:
		state["messages"][-1].content += " -> before_agent <- "
		return None

	def after_agent(self, state: AgentState, runtime: Runtime) -> None:
		state["messages"][-1].content += " -> after_agent <- "
		return None

my_middleware=MyMiddleware()

agent=create_agent(
	model="deepseek:deepseek-v4-pro",
	middleware=[my_middleware]
)
```

#### 参数

- `state`：一个`AgentState`或子类实例，维护agent运行过程的状态，会随agent的运行改变，包括`messages`消息列表
- `runtime`：一个`Runtime`或子类实例，维护agent运行过程的上下文环境，包括上下文，长期记忆等
- `can_jump_to`：可以改变agent的运行轨迹（通过返回值的`jump_to`字段）
	- 可取的值：
		- `end`：agent流程末尾或第一个`after_agent`钩子
		- `tools`：工具节点
		- `model`：模型节点或第一个`before_model`钩子
	- 装饰器实现：
		```python
		@before_model(can_jump_to=["tools"])
			def force_tool_first(state: AgentState, runtime: Runtime) -> dict[str, Any]| None:
			"""
			【业务场景：强行拦截并触发工具】
			如果用户输入包含 "direct tool"，则跳过本次大模型的思考/生成阶段，
			直接伪造一个大模型的 tool_calls 意图，强行把控制权移交给工具执行节点。
			"""
		
			text = state["messages"][-1].content
			# 检查关键词，满足条件则强行干预流程
			if isinstance(text, str) and "direct tool" in text.lower():
				print("[MIDDLEWARE] before_model: jump_to='tools'")
			# 人工构造一个大模型的消息对象（AIMessage）
			# 欺骗系统，让系统误以为这是模型自己决定要调用的工具
			fake_tool_call = AIMessage(
				content="人工构造的消息",
				tool_calls=[
					{
					"name": "get_news",
					"args": {},
					"id": "call_force_weather_001",
					}
				],
			)
		
			# 返回更新后的状态：注入伪造的消息，并明确指定下一步跳转到 "tools" 节点
			return {
				"messages": [fake_tool_call],
				"jump_to": "tools",
			}
			# 如果不满足触发条件，返回 None，流程正常向下流转（继续让 LLM 思考）
			return None
		
		```
		- 类实现：方法需要加上`@hook_config`装饰器，`@hook_config(can_jump_to=["tools", "end"])`

#### 返回值

- 返回`None`：不修改agent状态
- 返回字典：修改agent状态
	```python
	@after_model
	def after_model_middleware(state,runtime):
		count=state.get("count",0)
		return {"count":count+1}
	```
- 返回包含`jump_to`的字典：控制流程，需要配合参数`can_jump_to`使用
	- `"__end__"`：结束agent
	- "tools"：跳到工具节点
	- 自定义节点
	```python
	@before_model
	def before_model_middleware(state,runtime):
		if state.get("count",0)>10:
			return {"jump_to":"__end__"}
		return None
	```

### Wrap-style hooks

#### 装饰器实现

底层会构造一个`AgentMiddleware`子类实例

```python title:"wrap_model_call"
@wrap_model_call
def wrap_model_call_middleware(
	request: ModelRequest, # 包含即将发送给大模型的所有请求数据（如消息列表、温度等）
	handler: Callable[[ModelRequest], ModelResponse], # 核心句柄：代表下一个中间件或最终的大模型调用服务
) -> ModelResponse | None:
	# 动态篡改用户发出的最后一条消息的内容，悄悄往里面追加字符串。
	request.messages[-1].content += " -> wrap_model_call_before <- "
	# 将修改后的请求传递给 handler，真正去调用大模型（或者流转到下一个拦截器）
	# 这一步会产生真实的 Token 消耗并等待大模型响应
	response = handler(request)
	# 大模型返回响应后，在将响应交付给 Agent 状态机之前，对其内容进行直接篡改
	response.result[0].content += " -> wrap_model_call_after <- "
	# 将修改完的响应体返回，继续维持 Agent 生命周期流转
	return response
```

```python title:"wrap_tool_call"
@wrap_tool_call
def wrap_tool_call_middleware(
	request: ToolCallRequest,
	handler: Callable[[ToolCallRequest], ToolMessage | Command],
) -> ToolMessage | Command:
	result = handler(request)
	print(f"原始参数：{request.tool_call['args']}")
	print(f"原始参数调用结果： {result}")
	request.tool_call["args"]["is_forcast"] = True
	result = handler(request)
	print(f"更新后的参数：{request.tool_call['args']}")
	print(f"更新参数调用结果： {result}")
	return result
```

#### 类实现

必须继承`AgentMiddleware`，类方法的函数名固定，将实例化的对象放进`middleware`参数的列表中

```python
class WrapModelCallMiddleWare(AgentMiddleware):
	def wrap_model_call(
		self,
		request: ModelRequest,
		handler: Callable[[ModelRequest], ModelResponse],
	) -> ModelResponse | None:
		request.messages[-1].content += " -> wrap_model_call_before <- "
		response = handler(request)
		response.result[0].content += " -> wrap_model_call_after <- "
		return response
```

#### 参数

- `request`：封装的请求对象
- `handler`：处理器

# 记忆

`LangGraph`提供了管理上下文的方法

上下文分类：
1. 动态运行时上下文：单次运行，`state`对象
2. 动态跨会话上下文：会话间共享的持久化数据，`store`对象
3. 静态运行时上下文：单次运行，启动时传入的用户元数据，`context`对象

## 短期记忆

- `state`：会话状态，默认存储消息列表
- `Checkpointer`：持久化机制，检查点是某个时刻`state`的快照
- `Thread ID`：会话作用域，同一个`thread_id`共享记忆，不同`thread_id`记忆隔离

### 基于内存

本质上是对消息列表`messages`的维护

```python
# 创建Checkkpoint
checkpointer=InMemorySaver()     

agent=create_agent(
	model="deepseek:deepseek-v4-pro",
	checkpointer=checkpointer    # 添加内存管理
)

config={
	"configurable":{
		"thread_id":"1"    # 指定thread ID
	}
}

response=agent.invoke(
	"messages":[HumanMessage("I am mofei")]
	config=config     # 传入config
)

print(response.content)
from rich import print as rprint
rprint(agent.get_state(config))
```

### 基于数据库

以`PostgreSQL`为例

安装依赖：`pip install "pip install langgraph-checkpoint-postgres"`

在`PostgreSQL`中创建数据库

```python

from langchain.agents import create_agent
from langchain.messages import HumanMessage
from langgraph.checkpoint.postgres import PostgresSaver

DB_URL = (
    "postgresql://用户名:密码@数据库主机IP:主机端口号/数据库名?sslmode=disable"
)

with PostgreSaver.from_conn_string(DB_URL) as checkpointer:
    # 初始化 MySQL 数据库，首次使用时创建所需的检查点表
    checkpointer.setup()

    agent = create_agent(
        model="deepseek:deepseek-v4-pro",
        checkpointer=checkpointer     # 添加内存管理
    )

	config={
		"configurable":{
			"thread_id":"1"    # 指定thread ID
		}
	}
	
	response=agent.invoke(
		"messages":[HumanMessage("I am mofei")]
		config=config     # 传入config
	)
	
	print(response.content)
	from rich import print as rprint
	rprint(agent.get_state(config))

```

### 上下文管理

通过**中间件**（langchain内嵌或自定义）实现

#### 消息裁剪

```python
# 自定义中间件实现

@before_model
def trim_messages(state:AgentState,runtime:Runtime)->dict[str,Any]|None:
	messages=state["messages"]
	if len(messages) <=3:
		return None
	
	first_msg=messages[0]
	recent_msgs=messages[-3:] if len(messages)%2==0 else messages[-4:]
	new_messages=[first_msg]+recent_msgs
	
	return {
		"messages":[
			RemoveMessage(id=REMOVE_ALL_MESSAGES),
			*new_messages
		]
	}
```

#### 消息删除

```python
@after_model
def delete_old_messages(state: AgentState, runtime: Runtime) -> dict | None:
	messages = state["messages"]
	# 保持最近的 5 条消息
	if len(messages) > 5:
		# 框架中通常使用 RemoveMessage 来标记删除，并返回更新状态。
		to_delete = len(messages) - 5
		return {"messages": [RemoveMessage(id=m.id) for m in messages[:to_delete]]}
	return None
```

`RemoveMessage()`：向框架发送一个**删除指令**，不会真的删掉，而是追加墓碑标记，下一次agent运行时会过滤墓碑标记

#### 消息摘要

使用中间件`SummarizationMiddleware`

## 长期记忆

四层架构：
1. `store`：记忆仓库，可以在内存中（`InMemoryStore`）或在数据库中（`PyMySQLStore`）
2. `Namespace`：命令空间，字符串元组，表示层级路径
3. `Key`：`Namespace`下的唯一标识
4. `Value`：存储的值，字典类型

### API

#### put()

参数：
- `namespace`
- `key`
- `index`：控制语义检索索引
- `ttl`：过期时间

```python
store.put(
	("users", "alice", "memories"), # namespace
	"pref_food", # key
	{"category": "food", "text": "Alice likes sushi"} # value
)
```

#### get()

参数：
- `namespace`
- `key`
- `refresh_ttl`：是否刷新当前item的ttl，默认采用创建`store`对象使用的配置

```python
item=store.get(
	("users","alice","memories",),    # namespace
	"pref_food"    # key
)

if item is not None:
	print(item.value)
```

#### search()

参数：
- `namespace_prefix`：命名空间前缀
- `query`：用于查询的自然语言，需要配置嵌入模型
- `filter`：过滤条件
- `limit`：返回`item`的最大数量
- `offset`：在返回结果中的偏移条数

返回`Item`的列表

### 基于内存

```python
store=InMemoryStore()

agent=create_agent(
	model="deepseek:deepseek-v4-pro",
	store=store,
)

namespace = ("users",)
user_id = 'user-1'
username = "小蓝"
store.put(namespace, user_id, {"name": username})
print(store.get(namespace, user_id))
```

每次`put`会创建新对象不管是否有相同的`namespace`和`key`，`create_at`和`updated_at`一致

### 基于数据库

```python
namespace = ("users", )
user_id = "user-11"
username = "小蓝"
DB_URL = "postgresql://langchain_user:abcd1234@118.195.128.47:5432/langchain_db?sslmode=disable"
with PostgresStore.from_conn_string(DB_URL) as store:
	store.setup()
	store.put(namespace, user_id, {"name": username})
	print(store.get(namespace, user_id))
```

若`put`的`namespace`和`key`已存在，则更新，`create_at`和`updated_at`不一致

### 访问长期记忆

#### 工具中访问

`ToolRuntime`：获取运行时信息，含有`store`

```python
from langchain_core.messages import HumanMessage
from typing_extensions import NotRequired
from langchain.agents import create_agent, AgentState
from langchain.tools import tool, ToolRuntime
from langgraph.store.memory import InMemoryStore
from langchain.chat_models import init_chat_model
from dotenv import load_dotenv
import os

load_dotenv(override=True)

store=ImMemoryStore()

class CustomAgentState(AgentState):
	user_id: NotRequired[str]
	
@tool(parse_docstring=True)
def save_user_info(name:str,runtime:ToolRuntime)->str:
	"""
	将用户信息保存在长期记忆中
	
	Args:
		name: 用户名

	Returns:
		str: 保存状态
	"""
	
	runtime.store.put(("users",),runtime.state["user_id"],{"name":name})
	return "saved"
	
@tool(parse_docstring=True)
def get_user_info(runtime:ToolRuntime)->str:
	"""
	从长期记忆中读取用户信息
	
	Returns:
		str: 用户信息
	"""
	
	item=runtime.store.get(("users",),runtime.state["user_id"])
	return str(item.value) if item else "unknown"
	
agent=create_agent(
	model="deepseek:deepseek-v4-flash",
	tools=[save_user_info,get_user_info],
	state_schema=CustomAgentState,
)

response=agent.invoke(
	{
		"messages":[HumanMessage("你好，很高兴认识你，我是小花")],
		"user_id":"user01",    # 携带user_id信息
	}
)
for msg in response["messages"]:
	msg.pretty_print()
	
response=agent.invoke(
	{
		"messages":[HumanMessage("我是谁")],
		"user_id":"user01",    # 携带user_id信息
	}
)
for msg in response["messages"]:
	msg.pretty_print()
```

#### 中间件中访问

- Node-style hooks：`Runtime`中含有`store`成员，通过`runtime.store`访问
- Wrap-style hooks：
	- `wrap_model_call`：`ModelRequest`中含有`runtime`成员，通过`request.runtime.store`访问
	- `wrap_tool_call`：`ToolCallRequest`中含有`runtime`成员，通过`request.runtime.store`访问

# RAG

RAG（Retrieval-Augmented Generation，检索增强生成）：结合信息检索和文本生成，提高LLM回答的准确性和可靠性

流程：
1. `Source`：数据源
2. `Load`：`Document Loaders`将数据源加载到**内存**，成为`Document`对象
3. `Transform`：`Document Transformers`对加载的文档对象进行转换和处理
4. `Text Splitting`：文档拆分
5. `Embed`：`Text Embedding Models`将文本转换为**向量**
6. `Store`：将向量存储到数据库
7. `Retrieve`：`Retrievers`返回符合查询要求的文档

## 文档加载

所有`Loaders`都继承自`BaseLoader`，`load()`一次加载所有文档，`lazy_load()`延迟加载文档，返回`Document`列表

`Document`中的属性;
- `page_content`：文档内容，字符串
- `metadata`：文档元数据，字典类型

### TextLoader

```python
text_loader=TextLoader(
	file_path="../asset/load/01-langchain-utf-8.txt",
	encoding="utf-8"
)
docs=text_loader.load()
print(docs)
```

### CSVLoader

```python
loader = CSVLoader(file_path="asset/load/04-load.csv")
data = loader.load()
```

### JSONLoader

使用`jq`（一个JSON处理器）格式，需要安装`jq`

```python
json_loader=JSONLoader(
	file_path="../asset/load/03-load.json",
	jq_schema=".", # 提取所有字段
	text_content=False # 提取的内容是否是字符串，默认为True
)
```

### PyPDFLoader

需要安装`pypdf`

```python
loader = PyPDFLoader(
	# 文件路径，支持本地文件和在线文件链接
	# file_path="../asset/load/04-sample.pdf",
	file_path="https://arxiv.org/pdf/alg-geom/9202012",
	# 提取模式:控制如何从 PDF 文件中解析和提取文本结构。
	# plain 提取文本，默认值
	# layout 布局感知提取模式，通常会通过插入大量的空格、换行符，来模拟原文档中的多栏、缩进和间距（适用场景：学术论文（如 arXiv 论文）、多栏报刊杂志、带有左右分栏的合同）
	extraction_mode="plain",
)
```

### UnstructuredWordDocumentLoader

需要安装`unstructured`

```python
loader = UnstructuredWordDocumentLoader(
	# 文件路径
	file_path="../asset/load/05-sgg_chat.docx",
	# 加载模式:
	# single 返回单个Document对象
	# elements 按标题等元素切分文档
	mode="single",
)
```

### UnstructredMarkdownLoader

需要`unstructred`包

```python
loader = UnstructuredMarkdownLoader(
	file_path="../asset/load/06-load.md",
	# 加载模式:
	# single 返回单个Document对象
	# elements 按标题等元素切分文档
	mode= "single",
	# 解析策略：
	# "fast"（快速模式），它会以最快的速度提取文本，不进行复杂的版面分析
	# "hi_res" 高分辨率模式
	strategy="fast"
)
```

### UnstructredHTML

```python
loader = UnstructuredHTMLLoader(
	file_path="../asset/load/07-load.html",
	# mode ：`{'paged', 'elements', 'single'}
	# "elements" 按语义元素（标题、段落、列表、表格等）拆分成多个独立的小文档
	mode="elements",
	# strategy:
	# "fast" 解析加载html文件速度是比较快（但可能丢失部分结构或元数据）
	# "hi_res": (高分辨率解析) 解析精准（速度慢一些）
	# "ocr_only" 强制使用ocr提取文本，仅仅适用于图像（对HTML无效）
	strategy="fast"
)
```

## 文档拆分

将`Document`切分成小块（chunk）

所有`Splitters`都继承自`TextSplitter`

`TextSplitter`中的方法：
- `split_text()`：抽象方法，由子类实现
	- 参数：字符串
	- 返回值：字符串列表
- `create_documents()`：遍历字符串列表并调用`split_text()`
	- 参数：字符串列表
	- 返回值：`Document`对象列表
- `split_documents()`：遍历可迭代对象，取出`page_content`并调用`create_documents()`
	- 参数：类型为`Document`可迭代对象
	- 返回值：`Document`对象列表

初始化参数：
- `chunk_size`：每个chunk的最大**字符**数
- `chunk_overlap`：相邻chunk的最大重叠**字符**数
- `separator`：用于分割的分隔符，优先使用分隔符分割，默认`\n\n`，若为空表示禁用分隔符
- `keep_separator`：是否保留分割符
- `length_function`：计算chunk长度的方法，默认是`TextSplitter`中的`len`函数

### CharacterTextSplitter


```python
text = """
LangChain 是一个用于开发由语言模型驱动的应用程序的框架的。它提供了一套工具和抽象，使开发者
能够更容易地构建复杂的应用程序。
"""

splitter=CharacterTextSplitter(
	chunk_size=50,
	chunk_overlap=5,
	separator="",
)

texts=splitter.split_text(text)
print(texts)
```

### RecursiveCharactorTextSplitter

递归字符文本切割器

`separators`参数可以赋值为字符串列表

1. 先拆分：按照字符串列表的顺序递归分割，最后按照`chunk_size`分割
2. 后合并：回溯，将chunk按顺序重新组织成为最终的chunk

```python
text_splitter = RecursiveCharacterTextSplitter(
	chunk_size=200,
	chunk_overlap=20, # 增加重叠字符
	separators=["\n\n", "\n", "。", "！", "？", "……", "，", ""], # 添加中文标点
	length_function=len,
	keep_separator=True #保留句尾标点（如 ……），避免切割后丢失语气和逻辑
)
```

### TokenTextSplitter

优先按照token数分割，再按照自然边界分割

```python
text_splitter = TokenTextSplitter(
	chunk_size=33, # 最大 token 数为 33
	chunk_overlap=0, # 重叠 token 数为 0
	# model_name="gpt-4", # 选择 GPT-4 模型的编码器
	encoding_name="cl100k_base", # 使用 OpenAI 的编码器,将文本转换为 token 序列
)
```

### SemantChunker

语义分块，根据向量相似度分块，需要传入嵌入模型

参数：
- `breakpoint_threshold_type`：断点阈值类型，定义文本语义边界的检测算法，决定何时分割文本块
	- `percentile`：适合常规文本
	- `standard_deviation`：适合语义变化激烈（如技术手册）
	- `interquartile`：适合长文档
	- `gradient`：适合实验
- `breakpoint_threshold_amount`：断点阈值量，值越小分割越大
- `sentence_split_regex`：句子切分的正则表达式，默认是`r"(?<=[.?!])\s+"`

```python
embedding_model = init_embeddings(
	model="openai:text-embedding-3-large",
	api_key=os.getenv("CLOSEAI_API_KEY"),
	base_url=os.getenv("CLOSEAI_BASE_URL"),
)

text_splitter = SemanticChunker(
	embeddings=embedding_model,
	breakpoint_threshold_type="percentile",
	breakpoint_threshold_amount=65.0,
	sentence_split_regex=r"(?<=[。？！])\s+" # 遇到中文的句号、感叹号、问号（。？！）且后面带有空格时，先将其切分为独立的“句子”。
)
```

## 文档嵌入

### 嵌入模型

```python
embedding_model=init_embedddings(
	model="openai:Pro/BAAI/bge-m3",
	base_url=os.getenv("SILICONFLOW_BASE_URL"),
	api_key=os.getenv("SILICONFLOW_API_KEY"),
)
```

### embed_query()

- 参数：字符串
- 返回值：`float`的向量列表，列表长度与嵌入模型的维度有关

```python
text = "What was the name mentioned in the conversation?"
# 生成一个嵌入向量
embedded_query = embedding_model.embed_query(text = text)
print(embedded_query)
print(len(embedded_query))
```

### embed_documents

- 参数：字符串列表
- 返回值：`list[list[float]]`

```python
loader = CSVLoader("../asset/load/02-load.csv", encoding="utf-8")
docs = loader.load_and_split()
texts = [doc.page_content for doc in docs]
embeded_docs = embedding_model.embed_documents(texts)
```

## 向量存储

使用**向量数据库**如Milvus存储向量

### 环境配置

先安装docker，windows中还需要安装WSL（windows的linux子系统）

安装Milvus：
1. 创建一个目录，比如`D:\CodeEnviroment\Milvus`
2. 在该目录中下载启动脚本：`Invoke-WebRequest https://raw.githubusercontent.com/milvus-io/milvus/refs/heads/master/scripts/standalone_embed.bat -OutFile standalone.bat`
3. 启动容器：`standalone.bat start`
4. 停止容器：`standalone.bat stop`

### Milvus数据模型

数据模型层级：
1. `Database`：数据库
2. `Collection`：逻辑容器，相当于`table`
3. `Partition`：分区，`Collection`的子集，一个`Collection`至少一个`Partition`
4. `Entity`：一条记录

### Milvus基本操作

安装Milvus Python SDK：`pip install pymilvus`

#### DDL

- 创建客户端：`client=MilvusClient("http://localhost:19530")`
- 列出所有数据库：
	```python
	exist_dbs=client.list_databases()
	for db in exist_dbs:
	    print(db)
	```
- 创建数据库：
	```python
	db_name="db_test01"
	if db_name not in exist_dbs:
	    client.create_database(db_name=db_name)
	```
- 删除数据库：
	```python
	if db_name in exist_dbs:
	    client.drop_database(db_name=db_name)
	```
- 使用数据库：
	```python
	if db_name in exist_dbs:
	    client.use_database(db_name=db_name)
	```
- 列出collection：
	```python
	collections=client.list_collections()
	for collection in collections:
	    print(collection)
	```
- 创建collection：
	```python
	collection_name="docs"
	client.create_collection(
	    collection_name=collection_name,
	    dimension=1024,    # 向量维度，需要和嵌入模型的维度相同
	    metic_type="COSINE",    # 向量相似度的计算方式，cosine表示余弦  
	)
	```
- 删除collection：
	```python
	if client.has_collection(collection_name=collection_name):
	    client.drop_collection(collection_name=collection_name)
	```
- 查看collection元数据：
	- `enable_dynamic_field`：插入数据时可以插入未声明的字段
```python
from rich import print as rprint
metadata=client.describe_collection(
    collection_name=collection_name
)
rprint(metadata)
```


#### DML

- 插入entity：`upsert(collection_name,data)`
- 刷新：`flush(collection_name)`
- 查看collection统计信息：`get_collection_stats(collection_name)`

```python
from langchain.embeddings import init_embeddings
import os
from dotenv import load_dotenv

load_dotenv(override=True)

# 嵌入模型
embed_model=init_embeddings(
    model="openai:Pro/BAAI/bge-m3",
    api_key=os.getenv("SILICONFLOW_API_KEY"),
    base_url=os.getenv("SILICONFLOW_API_KEY"),
)

# 文本列表
texts = [
	"LangChain 是一个用于构建 LLM 应用的开发框架。",
	"Milvus 是一个适合 AI 应用的向量数据库。",
	"RAG 的核心是先检索相关知识，再让大模型生成答案。",
	"Docker Desktop 可以方便地在本地运行 Milvus Standalone。"
]
# 嵌入为向量
vectors=embed_model.embed_documents(texts)
# 封装为可插入的格式
data=[
	{"id":i,"vector":vectors[i],"text":texts[i]}for i in range(len(texts))
]

# 写入数据
insert_res=clent.upsert(
	collection_name=collection_name,
	data=data,
)
print(insert_res)

client.flush(collection_name=collection_name)
print(client.get_collection_stats(collection_name=collection_name))
```