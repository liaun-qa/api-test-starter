# api-test-starter

> 接口自动化测试脚手架（W2–W4 的练习仓，W4 末升级成 v1.0）
> 目标：**别人 clone 下来，照着 README 就能跑通。**

## 快速开始

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
pytest -q
```

## 当前覆盖

| 模块 | 状态 | 说明 |
|---|---|---|
| HTTP 基础练习 | ⬜ | W2 D1（httpbin） |
| requests 封装 | ⬜ | W3 D4 |
| pytest 用例 | ⬜ | W2 D5 起 |
| 参数化 + 数据外置 | ⬜ | W4 D1–D3 |
| 报告（HTML / Allure） | ⬜ | W4 D5 |
| 日志 + 脱敏 | ⬜ | W4 D6 |

> 打勾的规则：**代码能跑通**才打勾，不是「看完了」。

## 目录约定

```
api-test-starter/
├── config/      # 环境、base_url、超时（不硬编码在用例里）
├── api/         # 接口封装层：一个接口一个方法
├── data/        # 测试数据（YAML/CSV/JSON），与代码分离
├── utils/       # 断言助手、日志
├── tests/       # 测试用例
└── conftest.py  # 公共 fixture
```
