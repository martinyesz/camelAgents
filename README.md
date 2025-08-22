# Camel Agents 示例项目

## 项目概述
本项目包含两个使用Camel Agent框架的Python示例：
1. **健康顾问** (`health_consultant.py`)：模拟健康顾问角色，为患者提供饮食和锻炼建议。
2. **Python学习计划** (`python_learning_plan.py`)：模拟编程培训专家角色，帮助学生生成Python学习计划。

## 依赖安装
运行以下命令安装项目依赖：
```bash
pip install -r requirements.txt
```

## 示例说明
### 健康顾问
- 使用`AISocietyPromptTemplateDict`定义提示模板。
- 通过`TaskSpecifyAgent`生成任务。
- 依赖`ModelFactory`创建模型。

### Python学习计划
- 使用`CodePromptTemplateDict`定义提示模板。
- 通过`TaskSpecifyAgent`生成任务。
- 依赖`ModelFactory`创建模型。

## 运行示例
1. 确保已设置环境变量`MODELSCOPE_SDK_TOKEN`。
2. 运行示例脚本：
```bash
python health_consultant.py
python python_learning_plan.py
```