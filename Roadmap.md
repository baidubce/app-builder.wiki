# Q1 
## Components
- 无私有知识库版本的RAG，内置百度搜索，可以设置人设
- Function Call调用支持，新增已有组件作为工具被Function Call的描述
- 新增基础组件，基于代码解释器的NL2Figure，自然语言转图表

## AgentBase升级
- 新增本地UserSession和远程UserSession的支持，具备搭建完整多轮对话服务的能力
- 支持Chainlit、Streamlit作为对话前端使用
- 服务一键部署至云端

## AppBuilder OpenAPI
- 支持通过SDK创建AppBuilder的RAG，包括创建和上传知识、配置RAG、发布RAG、通过API调用等

# Q2
## AppBuilder AgentBuilder OpenAPI
- 支持通过SDK创建AppBuilder的AgentBuilder，包括定义RAG相关配置、自定义工具、官方提供工具配置等

## AgentOps相关，包括部署、Tracing、Profiling
- 通过命令行的方式进行Agent服务的部署，提供部署服务的可观测能力
 
