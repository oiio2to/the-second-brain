# PostgreSQL

## 是什么

世界上最先进的开源关系型数据库之一（自称"the world's most advanced open source database"）。支持 JSON、全文搜索、地理数据、向量扩展（pgvector）等多种高级功能，比 MySQL 功能更丰富。Supabase 将其作为底层数据库引擎。

## 在 AI 应用中的角色

- 存储对话历史、用户记忆、关系数据
- 通过 pgvector 扩展支持向量检索（替代专用向量数据库）
- Row Level Security 实现数据权限控制

> **比喻**：MySQL 像 Excel（简单直观够用），PostgreSQL 像 Excel + Python（不仅存数据，还能在数据库内部做复杂计算和分析）。AI 应用中的对话记录、记忆数据都靠它存着。
