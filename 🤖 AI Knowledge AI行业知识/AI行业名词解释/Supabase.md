# Supabase

## 是什么

一个开源的 BaaS（Backend as a Service）平台，被称为"开源版 Firebase"。它以 PostgreSQL 数据库为核心，在上面封装了实时订阅、用户认证、文件存储、Edge Functions 等功能。特别适合个人开发者和小型团队——不需要写后端代码就能获得完整的数据库 + API。

## 核心能力

- **PostgreSQL 数据库**：完整 SQL 能力，不是简化版 NoSQL
- **自动生成 API**：建表即自动生成 RESTful API，无需手写接口
- **实时订阅**：数据库变化可实时推送到前端
- **Row Level Security**：在数据库层面控制权限

> **比喻**：Supabase 像一个组装好的厨房——数据库（冰箱）、认证（门禁）、存储（储物柜）、实时推送（传菜铃）全部集成好了。你只需要在前台（前端）写菜单，不用自己盖厨房（搭后端）。
