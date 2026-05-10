# Playwright UI 自动化测试框架

基于 **Playwright + pytest** 的企业级 Web UI 自动化测试框架，采用页面对象模式（POM）设计，集成 Allure 测试报告系统。

## 🌟 项目特色

- ✅ **页面对象模式（POM）** - 高复用、易维护的测试代码结构
- ✅ **智能等待机制** - Playwright 自动等待元素，无需手动 sleep
- ✅ **多浏览器支持** - Chromium / Firefox / WebKit
- ✅ **Allure 报告** - 美观的测试报告，支持截图/录屏/trace 追踪
- ✅ **Mock 接口测试** - 模拟各种 HTTP 响应场景（400/500/超时）
- ✅ **Fixture 分层管理** - session/module/function 三级作用域
- ✅ **参数化测试** - 数据驱动，覆盖边界值场景
- ✅ **安全配置** - 环境变量管理敏感信息，.gitignore 防护

## 📁 项目结构

```
playwright-ui/
├── cases/              # 测试用例集
│   ├── test_login.py          # 登录功能测试
│   ├── test_register.py       # 注册功能测试
│   ├── test_add_project.py    # 添加项目测试
│   ├── test_project_list.py   # 项目列表测试
│   ├── test_add_module.py     # 添加模块测试
│   ├── test_env_list.py       # 环境列表测试
│   └── conftest.py            # 用例级 fixture 配置
├── pages/              # 页面对象封装（POM）
│   ├── login_page.py          # 登录页
│   ├── register_page.py       # 注册页
│   ├── add_project_page.py    # 添加项目页
│   ├── project_list_page.py   # 项目列表页
│   ├── add_module_page.py     # 添加模块页
│   └── list_env_page.py       # 环境列表页
├── mocks/              # Mock 数据
│   └── mock_api.py            # API 接口模拟
├── plugins/            # pytest 扩展插件
│   ├── pytest_playwright.py   # Playwright 集成
│   └── pytest_base_url_plugin.py
├── conftest.py         # 全局 fixture 配置
├── pytest.ini          # pytest 配置文件
├── run.py              # 运行入口
├── requirements.txt    # 依赖清单
└── .env.example        # 环境变量模板
```

## 🚀 快速开始

### 1. 环境准备

```bash
# 克隆项目
git clone <your-repo-url>
cd playwright-ui

# 安装依赖
pip install -r requirements.txt

# 安装浏览器驱动
playwright install
```

### 2. 配置环境变量

```bash
# 复制环境变量模板
cp .env.example .env

# 编辑 .env 文件，填入你的测试账号信息
# BASE_URL=http://your-server.com
# TEST_USERNAME=your_username
# TEST_PASSWORD=your_password
```

### 3. 运行测试

```bash
# 方式 1：使用 run.py
python run.py

# 方式 2：直接使用 pytest
pytest --alluredir ./reports

# 方式 3：指定特定测试
pytest cases/test_login.py -v
```

### 4. 查看报告

```bash
# 生成并打开 Allure 报告
allure serve ./reports

# 或生成静态报告
allure generate ./reports -o ./allure_report --clean
# 然后打开 allure_report/index.html
```

## 🎯 核心功能演示

### 页面对象模式（POM）

```python
# pages/login_page.py
class LoginPage:
    def __init__(self, page: Page):
        self.locator_username = page.get_by_label("用户名:")
        self.locator_password = page.get_by_label("密码:")
        self.locator_login_btn = page.locator('text=立即登录')
    
    def login(self, username, password):
        self.locator_username.fill(username)
        self.locator_password.fill(password)
        self.locator_login_btn.click()

# cases/test_login.py
def test_login_success(login_page: LoginPage):
    login_page.login("admin", "123456")
    expect(login_page.page).to_have_url("/index.html")
```

### Mock 接口测试

```python
from mocks import mock_api

def test_add_project_400(self, page: Page):
    """测试项目名称重复场景"""
    page.route(**mock_api.mock_project_400)  # 模拟 400 响应
    self.add_project.click_save_button()
    expect(self.add_project.locator_boot_box).to_contain_text('已存在')
```

### 参数化测试

```python
@pytest.mark.parametrize("username,password,expected", [
    ['', '123456', '不能为空'],
    ['a' * 31, '123456', '用户名称1-30位字符'],
    ['hello!@#', '123456', '不能有特殊字符'],
])
def test_login_validation(username, password, expected):
    self.login.fill_username(username)
    self.login.click_login_button()
    expect(self.login.locator_error).to_contain_text(expected)
```

## 🛠️ 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Python | 3.8+ | 编程语言 |
| Playwright | 1.40+ | 浏览器自动化 |
| pytest | 7.0+ | 测试框架 |
| allure-pytest | 2.13+ | 测试报告 |
| requests | 2.31+ | HTTP 请求 |

## 📊 Allure 报告展示

![Allure Report](docs/images/allure-report.png)

报告包含：
- 📈 测试趋势图
- ✅ 通过率统计
- 🖼️ 失败截图
- 🎥 失败录屏
- 🔍 Trace 日志追踪

## 🔒 安全说明

本项目遵循安全编码规范：

1. **敏感信息管理** - 使用 `.env` 文件存储账号密码，不提交到 Git
2. **.gitignore 配置** - 排除 reports、test-results 等包含敏感数据的目录
3. **密码脱敏** - Allure 报告中对密码字段进行掩码处理
4. **定期清理** - 测试完成后清理临时文件

## 💡 最佳实践

### 定位器选择优先级

```
✅ get_by_label()     - 语义化最强，推荐首选
✅ get_by_text()      - 匹配可见文本
✅ get_by_role()      - WAI-ARIA 标准
✅ get_by_placeholder - 输入框提示文字
❌ XPath/CSS          - 易受样式变化影响
```

### Fixture 作用域设计

```python
@pytest.fixture(scope="session")    # 整个测试会话共享（如全局登录）
@pytest.fixture(scope="module")     # 模块内共享（如独立上下文）
@pytest.fixture(scope="function")   # 每个用例独立（默认）
```

### 断言原则

- ✅ 每个用例至少 1 个断言
- ✅ 优先断言用户可见的变化（URL/Title/提示语）
- ✅ 重要操作增加数据库校验
- ✅ 使用 Playwright 的 expect API（自动重试）

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 👨‍💻 作者

**Your Name**

- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🙏 致谢

- [Playwright 官方文档](https://playwright.dev/python/)
- [pytest 官方文档](https://docs.pytest.org/)
- [Allure 官方文档](https://docs.qameta.io/allure/)

---

**⭐ 如果这个项目对你有帮助，请给个 Star！**
