> oat++是web开发框架

# Controller

负责与前端交互，处理http请求

## ENDPOINT

```cpp

using namespace oatpp::web::server::handler;

#include OATPP_CODEGEN_BEGIN(ApiController) ///< Begin ApiController codegen section

class MyController : public oatpp::web::server::api::ApiController {

	MyController(OATPP_COMPONENT(std::shared_ptr<ObjectMapper>, objectMapper) /* Inject object mapper */)
	    : oatpp::web::server::api::ApiController(objectMapper) {
	    // 配置默认认证处理器，指定认证域
		setDefaultAuthorizationHandler(std::make_shared<BasicAuthorizationHandler>("my-realm"));  
	}

	//给putUser接口添加跨域处理支持
	ADD_CORS(putUser)
	
	//接口描述
	ENDPOINT_INFO(putUser) {
	  // general
	  info->summary = "Update User by userId";    //接口摘要
	  info->addConsumes<Object<UserDto>>("application/json");    //接口接收JSON格式的UserDto数据类型
	  info->addResponse<Object<UserDto>>(Status::CODE_200, "application/json");    //200响应JSON格式的UserDto数据
	  info->addResponse<String>(Status::CODE_404, "text/plain");
	  //设置URL路径参数的描述信息
	  info->pathParams["userId"].description = "User Identifier";
	}
	
	// 定义http接口
	ENDPOINT("PUT",    //PUT方法
			"/users/{userId}",    //URL路径 
			putUser,    //接口函数名
		    PATH(Int64, userId),    //获取URL中的参数存到userId
		    BODY_DTO(Object<UserDto>, userDto))    //将JSON转化为UserDto对象，存到userDto
			BODY_STRING(String, userInfo))    //将字符串形式的body存到UserInfo
			HEADER(String, userAgent, "User-Agent")    //获取请求头的字段值，存到String类型的userAgent变量中
			QUERY(Int32, age))    //获取查询参数，存到Int32的age变量中，比如url为/users?age=20&name=Tom
			REQUEST(const std::shared_ptr<IncomingRequest>&, request))    //将整个http请求存到const std::shared_ptr<IncomingRequest>&类型的request变量中
			AUTHORIZATION(    //获取认证信息
				std::shared_ptr<DefaultBasicAuthorizationObject>,    //认证对象类型
				authObject),    //存认证信息的变量
	
	{
		//身份认证校验
		OATPP_ASSERT_HTTP(
			//判断条件
		    authObject->userId == "Ivan" &&
		    authObject->password == "admin"&&
			authObject->token == "4e99e8c12de7e01535248d2bac85e732",    //令牌  
		    Status::CODE_401,    //条件不成立的响应状态码
		    "Unauthorized"    //条件不成立的错误信息
		);
		userDto->id = userId;
		return createDtoResponse(
		  Status::CODE_200,    //响应状态码
		  // updateUser: 处理逻辑
		  m_database->updateUser(userDto));    //响应数据
	}
}

#include OATPP_CODEGEN_END(ApiController) ///< End ApiController codegen section
```

- `createDtoResponse`：将DTO对象转换成HTTP响应，自动完成DTO到JSON的转换

## ENDPOINT_ASYNC

异步接口

```cpp

class MyController : public oatpp::web::server::api::ApiController {
public:
	typedef MyController __ControllerType;

	ENDPOINT_ASYNC("GET", "/", Root /* Name of the Coroutine */) {
	
	//shared_ptr<IncomingRequest> request; - is available as a property of the class
	
	//初始化协程，创建controller和request
	ENDPOINT_ASYNC_INIT(Root) ///< Generate constructor and default fields
	//协程执行入口
	Action act() override {
		return _return(controller->createResponse(Status::CODE_200, "Hello Async"));
	}
};
```

## 自定义授权

### 授权对象

```cpp
class MyAuthorizationObject : public oatpp::web::server::handler::AuthorizationObject {
public:

  MyAuthorizationObject(const oatpp::String& pUserId)
    : userId(pUserId)
  {}
  oatpp::String userId;    // 用户信息
};
```

### 授权处理器

```cpp
class MyBasicAuthorizationHandler : public oatpp::web::server::handler::BasicAuthorizationHandler {
public:

	MyBasicAuthorizationHandler()
	: BasicAuthorizationHandler("my-realm")    //指定认证域
	{}
	
	// 认证方法重写
	std::shared_ptr<AuthorizationObject> authorize(const oatpp::String& userId, const oatpp::String& password) override {
		if(userId == "admin" && password == "admin") {
			// 设置用户信息
			return std::make_shared<MyAuthorizationObject>("uid-admin");
		}
		return nullptr;
	}
};
```

### 使用自定义授权

1. `controller`的构造函数中设置授权处理器：`setDefaultAuthorizationHandler(std::make_shared<MyBasicAuthorizationHandler>());`
2. 端点获取认证信息：`AUTHORIZATION(std::shared_ptr<MyAuthorizationObject>, authObject)`
3. 校验：`OATPP_ASSERT_HTTP(authObject->userId == "uid-admin", Status::CODE_401, "Unauthorized");`

# Client

```cpp
class UserService : public oatpp::web::client::ApiClient {
public:

  API_CLIENT_INIT(UserService)    //初始化客户端

  //声明http请求方法
  API_CALL(    //参数与ENDPOINT类似
	  "GET",    //请求方法
	  "/users",     //请求路径
	  getUsers)      //生成的请求名
  API_CALL("GET", "/users/{userId}", getUserById, 
	  PATH(Int64, userId))    //带参数的请求路径
};
```

`ApiClient`可以实现声明式服务调用

# DTO

## 定义


```cpp
#include "oatpp/core/Types.hpp"
#include "oatpp/core/macro/codegen.hpp"

#include OATPP_CODEGEN_BEGIN(DTO) ///< Begin DTO codegen section

class User : public oatpp::DTO {

	//初始化DTO
	DTO_INIT(
	  User,     //当前DTO类名
	  DTO /* extends */)    //父类DTO类名
	  
	//字段信息
	DTO_FIELD_INFO(name) {
	  info->description = "user first name"; //<-- Fields description is integrated with Swagger-UI.
	}

	//定义字段
	DTO_FIELD(
	  String,     //字段类型
	  name,    //字段名
	  "user-name"    //映射到JSON的字段名
	);
	DTO_FIELD(Int32, age)=18;    //默认值
	DTO_FIELD(Object<User>, user);
};

#include OATPP_CODEGEN_END(DTO) ///< End DTO codegen section
```

## 类型

基本类型：
- `Int8`
- `UInt8`
- `Int16`
- `UInt16`
- `Int32`
- `UInt32`
- `Int64`
- `UInt64`
- `Float32`
- `Float64`
- `Boolean`

容器：
- `Vector<T>`
- `List<T>`
- `UnorderdSet<T>`
- `Fields<T>`：`std::list<std::pair<Key, Value>>`
- `UnorderdFields<T>`：`std::unordered_map<Key, Value>`

特殊类型：
- `String`
- `Object<T>`：DTO的封装类，内部有`std::shared_ptr<T>`
- `Any`：任何可映射的类型

## 实例化

```cpp
auto user = User::createShared();
user->name = "Ivan";
user->surname = "Ovsyanochka";
user->age = 24;
user->familyMembers = {}; // Initialize empty map.
user->additionalNotes = {}; // Initialize empty map.
```

## 序列化&反序列化

```cpp
#include "oatpp/parser/json/mapping/ObjectMapper.hpp"

//创建JSON object mapper
auto jsonObjectMapper = oatpp::parser::json::mapping::ObjectMapper::createShared();

//序列化为json字符串
oatpp::String json = jsonObjectMapper->writeToString(user); 
//反序列化
auto cloneOfUser = jsonObjectMapper->readFromString<oatpp::Object<User>>(json);
```

# 上传文件

## 同步

```cpp
#include "oatpp/web/mime/multipart/FileStreamProvider.hpp"
#include "oatpp/web/mime/multipart/InMemoryPartReader.hpp"
#include "oatpp/web/mime/multipart/Reader.hpp"
#include "oatpp/web/mime/multipart/PartList.hpp"

namespace multipart = oatpp::web::mime::multipart;

//...

ENDPOINT("POST", "test/multipart-all", uploadMultipart,
	   REQUEST(std::shared_ptr<IncomingRequest>, request))
{

	//用于保存part的容器
	auto multipart = std::make_shared<multipart::PartList>(request->getHeaders());
	
	//创建解析各个part的解析器
	multipart::Reader multipartReader(multipart.get());
	
	//配置将part1读进内存
	multipartReader.setPartReader("part1", multipart::createInMemoryPartReader(256 /* max-data-size */));
	
	//配置将part2直接读进指定文件
	multipartReader.setPartReader("part2", multipart::createFilePartReader("/path/to/file"));
	
	//配置其他默认读取器为读进内存
	multipartReader.setDefaultPartReader(multipart::createInMemoryPartReader(16 * 1024 /* max-data-size */));
	
	//解析part
	request->transferBody(&multipartReader);
	
	/* Print number of uploaded parts */
	OATPP_LOGD("Multipart", "parts_count=%d", multipart->count());
	
	//获取part1
	auto part1 = multipart->getNamedPart("part1");
	
	/* Assert part is not null */
	OATPP_ASSERT_HTTP(part1, Status::CODE_400, "part1 is null");
	
	/* Print in-memory value of "part1" */
	OATPP_LOGD("Multipart", "part1='%s'", part1->getInMemoryData()->c_str());
	
	//获取part2
	auto filePart = multipart->getNamedPart("part2");
	
	/* Assert part is not null */
	OATPP_ASSERT_HTTP(filePart, Status::CODE_400, "part2 is null");
	
	//获取文件的输入流，可以读取filePart的数据
	auto inputStream = filePart->getInputStream();
	
	// TODO：处理文件流
	
	//返回响应
	return createResponse(Status::CODE_200, "OK");
}
```

## 异步

```cpp
#include "oatpp/web/mime/multipart/FileStreamProvider.hpp"
#include "oatpp/web/mime/multipart/InMemoryPartReader.hpp"
#include "oatpp/web/mime/multipart/Reader.hpp"
  
  namespace multipart = oatpp::web::mime::multipart;
  
//...

ENDPOINT_ASYNC("POST", "test/multipart-all", MultipartUpload) {

	ENDPOINT_ASYNC_INIT(MultipartUpload)
	
	/* Coroutine State */
	std::shared_ptr<multipart::Multipart> m_multipart;
	
	Action act() override {
	
	  m_multipart = std::make_shared<multipart::Multipart>(request->getHeaders());
	  auto multipartReader = std::make_shared<multipart::AsyncReader>(m_multipart);
	
	  /* Configure to read part with name "part1" into memory */
	  multipartReader->setPartReader("part1", multipart::createAsyncInMemoryPartReader(256 /* max-data-size */));
	
	  /* Configure to stream part with name "part2" to file */
	  multipartReader->setPartReader("part2", multipart::createAsyncFilePartReader("/path/to/file"));
	
	  /* Configure to read all other parts into memory */
	  multipartReader->setDefaultPartReader(multipart::createAsyncInMemoryPartReader(16 * 1024 /* max-data-size */));
	
	  //解析part并继续执行onUploaded函数的协程
	  return request->transferBodyAsync(multipartReader).next(yieldTo(&MultipartUpload::onUploaded));
	
	}

	Action onUploaded() {
	
	  /* Print number of uploaded parts */
	  OATPP_LOGD("Multipart", "parts_count=%d", m_multipart->count());
	
	  /* Get multipart by name */
	  auto part1 = m_multipart->getNamedPart("part1");
	
	  /* Asser part not-null */
	  OATPP_ASSERT_HTTP(part1, Status::CODE_400, "part1 is null");
	
	  /* Print value of "part1" */
	  OATPP_LOGD("Multipart", "part1='%s'", part1->getInMemoryData()->c_str());
	
	  /* Get multipart by name */
	  auto filePart = m_multipart->getNamedPart("part2");
	
	  /* Asser part not-null */
	  OATPP_ASSERT_HTTP(filePart, Status::CODE_400, "part2 is null");
	
	  /* Get part data input stream */
	  auto inputStream = filePart->getInputStream();
	
	  // TODO - process file stream.
	
	  return _return(controller->createResponse(Status::CODE_200, "OK"));
	
	}

};
```

## 流式传输

```cpp
#include "oatpp/core/data/stream/FileStream.hpp"

// ...

ENDPOINT("POST", "/upload", upload, REQUEST(std::shared_ptr<IncomingRequest>, request)) {
    oatpp::data::stream::FileOutputStream fileOutputStream("/path/to/file");
    request->transferBodyToStream(&fileOutputStream); // transfer body chunk by chunk
    return createResponse(Status::CODE_200, "OK");
}
```

# 组件

- `OATPP_CREATE_COMPONENT`：创建组件
- `OATPP_COMPONENT`：获取组件

创建组件：
```cpp
#ifndef AppComponent_hpp
#define AppComponent_hpp

#include "oatpp/parser/json/mapping/ObjectMapper.hpp"

#include "oatpp/web/server/HttpConnectionHandler.hpp"
#include "oatpp/network/tcp/server/ConnectionProvider.hpp"

#include "oatpp/core/macro/component.hpp"

/**
 *  Class which creates and holds Application components and registers components in oatpp::base::Environment
 *  Order of components initialization is from top to bottom
 */
class AppComponent {
public:

	  /**
	   *  Create ConnectionProvider component which listens on the port
	   */
	  OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::network::ServerConnectionProvider>, serverConnectionProvider)([] {
	    return oatpp::network::tcp::server::ConnectionProvider::createShared({"localhost", 8000, oatpp::network::Address::IP_4});
	  }());
	
	/**
	*  Create Router component
	*/
	OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::web::server::HttpRouter>, httpRouter)([] {
	return oatpp::web::server::HttpRouter::createShared();
	}());
	
	/**
	*  Create ConnectionHandler component which uses Router component to route requests
	*/
	OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::network::ConnectionHandler>, serverConnectionHandler)([] {
	OATPP_COMPONENT(std::shared_ptr<oatpp::web::server::HttpRouter>, router); // get Router component
	return oatpp::web::server::HttpConnectionHandler::createShared(router);
	}());
	
	/**
	*  Create ObjectMapper component to serialize/deserialize DTOs in Contoller's API
	*/
	OATPP_CREATE_COMPONENT(std::shared_ptr<oatpp::data::mapping::ObjectMapper>, apiObjectMapper)([] {
	return oatpp::parser::json::mapping::ObjectMapper::createShared();
	}());

};

#endif /* AppComponent_hpp */
```