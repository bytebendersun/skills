---
name: zentao-automation
description: 禅道系统自动化处理工具，用于自动登录禅道、提取问题列表、处理问题、测试修复效果并更新Bug状态。
---

# 禅道自动化处理工具

## 概述

本技能工具集成chrome-devtools-mcp，实现禅道系统的自动化处理流程，包括登录、问题提取、问题处理、测试验证和Bug状态更新等功能。

## 工作流程

### 1. 自动登录禅道系统

- 集成chrome-devtools-mcp工具实现自动登录
- 导航逻辑：
  - 如果对话中指定了项目，导航至该项目下的Bug列表页面
  - 如果未指定项目，自动导航至"我的问题"列表页面

### 2. 提取问题列表

- 完整提取所有问题信息
- 包括问题ID、标题、描述、优先级、状态等
- 支持分页加载和数据完整性校验

### 3. 处理问题

- 根据问题描述识别相关需求
- 分析需要修改的代码或配置文件
- **重要原则：**
  - 不允许自行生成新的接口
  - 只允许在定位到的问题原有业务上进行修改
  - 按照阿里巴巴Java开发手册进行代码验证

### 4. 测试验证

- 执行内部测试验证修改效果
- **环境配置：**
  - 默认使用test环境
  - 支持通过参数指定测试环境
  - 使用JDK 1.8作为运行环境
  - Maven配置：
    * Maven安装路径：C:\maven\apache-maven-3.6.1
    * Maven配置文件路径：C:\maven\apache-maven-3.6.1\conf\settings.xml
    * 本地Maven仓库路径：C:\maven\repository

### 5. 更新Bug状态

- 自动编辑禅道Bug页面
- 将测试报告填写到备注字段
- 保存修改内容

### 6. 批量处理

- 完成当前问题后自动处理下一个问题
- 支持处理过程中的异常情况

## 核心脚本

### 登录脚本
- `scripts/login_zentao.py` - 实现禅道自动登录功能

### 问题提取脚本
- `scripts/extract_issues.py` - 提取问题列表信息

### 问题处理脚本
- `scripts/process_issue.py` - 处理单个问题

### 测试脚本
- `scripts/test_fix.py` - 测试修复效果

### Bug更新脚本
- `scripts/update_bug.py` - 更新Bug状态

### 超时处理模块
- `scripts/timeout_handler.py` - 处理操作超时情况

## 参考文档

### 工作流程说明
- `references/workflow.md` - 详细工作流程说明

### 禅道API说明
- `references/zentao_api.md` - 禅道系统页面结构和操作步骤

### 阿里巴巴Java开发手册参考
- `references/alibaba_java.md` - 代码验证要点

## 超时处理机制

- 监控各个操作的执行时间
- 当操作超过设定时间阈值时，记录错误并自动进入下一个问题处理
- 提供可配置的超时时间设置

## 使用场景

- 批量处理禅道系统中的Bug
- 自动化测试和验证修复效果
- 标准化Bug处理流程
- 提高开发效率和问题处理速度
