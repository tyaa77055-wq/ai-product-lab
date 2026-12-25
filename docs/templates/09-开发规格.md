# 09 开发规格

## 1. 运行目标

- 本地启动方式：
- 线上 Demo 地址：
- 测试账号：

## 2. 系统结构

```text
用户界面 → 后端接口 → 会话状态 → 模型调用 → 结构化输出 → 数据保存
```

## 3. 数据表

### users

- id：
- created_at：

### sessions

- id：
- user_id：
- target_role：
- status：
- created_at：

### messages

- id：
- session_id：
- role：
- content：
- created_at：

### evaluations

- session_id：
- dimension_scores：
- evidence：
- next_practice：

## 4. 模型接口

- 模型：
- 输入：
- 输出格式：
- 超时处理：
- 失败处理：
- 成本记录：

## 5. 开发顺序

- [ ] 静态页面
- [ ] 用户输入
- [ ] 模型调用
- [ ] 连续追问
- [ ] 反馈报告
- [ ] 历史记录
- [ ] 异常处理
- [ ] Docker 部署
