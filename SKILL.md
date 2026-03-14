# 物流查询助手 (Logistics Skill)

CLI工具，帮助用户查询和管理快递物流信息。

## 功能

- **单号查询** - 支持多家快递公司物流追踪
- **自动识别** - 智能识别快递公司
- **批量查询** - 同时查询多个快递单号
- **订阅提醒** - 物流状态变更自动通知
- **历史记录** - 保存查询历史，方便回顾
- **扫码录入** - 支持扫码快速录入单号

## 支持的快递公司

| 快递公司 | 代码 | 支持状态 |
|---------|------|---------|
| 顺丰速运 | sf | ✅ 完整支持 |
| 中通快递 | zto | ✅ 完整支持 |
| 圆通速递 | yto | ✅ 完整支持 |
| 申通快递 | sto | ✅ 完整支持 |
| 韵达速递 | yunda | ✅ 完整支持 |
| 百世快递 | best | ✅ 完整支持 |
| 京东物流 | jd | ✅ 完整支持 |
| 邮政EMS | ems | ✅ 完整支持 |
| 德邦快递 | deppon | ✅ 完整支持 |
| 极兔速递 | jt | ✅ 完整支持 |
| 菜鸟裹裹 | cainiao | ✅ 完整支持 |
| 丹鸟物流 | danniao | ✅ 完整支持 |

## 安装

```bash
cd ~/.openclaw/skills/logistics
pip install -r requirements.txt
```

## 使用方法

### 1. 查询单个快递
```bash
# 自动识别快递公司
python logistics.py query SF1234567890

# 指定快递公司
python logistics.py query SF1234567890 --carrier sf
python logistics.py query 1234567890 --carrier zto
```

### 2. 批量查询
```bash
python logistics.py batch SF1234567890 ZTO9876543210 YT555666777
```

### 3. 查询历史记录
```bash
# 显示最近10条查询记录
python logistics.py history

# 显示最近30条
python logistics.py history --limit 30

# 搜索特定单号
python logistics.py history --search SF1234567890
```

### 4. 订阅物流提醒
```bash
# 订阅单号状态变更提醒
python logistics.py subscribe SF1234567890

# 取消订阅
python logistics.py unsubscribe SF1234567890

# 查看所有订阅
python logistics.py subscriptions
```

### 5. 扫码录入单号
```bash
# 使用摄像头扫描快递单条码
python logistics.py scan

# 扫描并立即查询
python logistics.py scan --query
```

### 6. 快递公司列表
```bash
python logistics.py carriers
```

## 数据存储与安全

### 存储架构
- **主目录**: `~/.openclaw/data/logistics/secure/` (加密存储)
- **查询历史**: `history.db` (SQLite数据库，AES-256加密)
- **订阅数据**: `subscriptions.enc` (加密存储)
- **配置文件**: `config.json` (加密存储)
- **加密密钥**: `.key` (权限 600)

### 隐私保护
1. **加密存储**: 所有敏感数据使用 Fernet 加密 (AES-256)
2. **本地优先**: 数据仅存储在本地，不上传云端
3. **数据控制**: 支持一键清除所有个人数据
4. **透明审计**: 可查看所有存储的文件和权限

### 隐私控制命令
```bash
# 查看隐私信息
python logistics.py privacy info

# 清除所有个人数据  
python logistics.py privacy clear

# 导出加密数据（备份）
python logistics.py privacy export
```

## 技术实现

- Python 3.8+ 异步架构
- SQLite 本地数据存储 (加密)
- 多家快递 API 聚合查询
- 智能单号识别算法
- 支持二维码扫描 (OpenCV + pyzbar)

## 依赖

- Python 3.8+
- `aiohttp>=3.9.0` (异步HTTP请求)
- `cryptography>=42.0.0` (加密库)
- `qrcode>=7.4.0` (二维码生成)
- `pyzbar>=0.1.9` (二维码识别)
- `opencv-python>=4.9.0` (图像处理)

## 注意事项

1. 首次使用会自动创建加密存储目录
2. 查询频率建议不要过于频繁，避免触发API限制
3. 部分快递公司需要验证码时，会提示手动输入
4. 订阅功能需要保持程序运行或使用系统定时任务

## API 数据源

- 快递100 API (主要数据源)
- 菜鸟裹裹 API
- 各快递公司官方 API (备用)

## 更新日志

### v1.0.0
- 初始版本发布
- 支持12家主流快递公司
- 单号自动识别功能
- 批量查询功能
- 本地加密存储
