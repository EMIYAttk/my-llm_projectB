渐进式技能加载智能体（Agent Skills）：

针对大模型上下文长度限制与token消耗问题，实现单智能体渐进式技能加载架构——仅暴露一个`load_skill`基础工具;

通过`SkillMiddleware`中间件动态拦截模型调用，根据技能状态`SkillState`按需注入天气查询、搜索、铁路查询等自定义技能;

实现了工具集（支持自定义工具函数或mcp工具）的动态注册。此架构使智能体能够自主决定加载所需技能，显著减少无效上下文长度与token开销，提升响应效率。

当前项目的所有依赖项安装命令如下： pip install langchain langchain-openai dotenv

pip install langchain-huggingface

pip install sqlalchemy pymysql loguru

pip install langgraph-checkpoint-postgres

安装完依赖后，要创建一个.env文件在项目根文件夹路径下，在.env文件里填入OPENAI_BASE_URL，OPENAI_API_KEY等环境变量。 在env_utils.py里进行导入，支持第三方api调用网站，只要改变OPENAI_BASE_URL的值和对应密钥即可。

