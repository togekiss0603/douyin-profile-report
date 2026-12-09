# 抖音收藏夹用户画像报告

二次元漫画风格的个人抖音收藏数据分析报告，基于抖音官方 CLI（v1.0.12）的只读接口生成。

## 在线查看

https://togekiss0603.github.io/douyin-profile-report/

## 数据说明

- 数据来自抖音官方 CLI 的 `user favorites` 接口，仅覆盖「收藏」一类
- 浏览历史、点赞列表、推荐流该版本无接口，不在分析范围内
- 数据为静态快照，更新需重新扫码授权后运行本地更新脚本

## 本地更新

```bash
python3 tools/update.py all     # 检查票据 → 必要时扫码 → 拉数据 → 重建 → 推送
python3 tools/update.py serve   # 启动本地扫码更新控制台 http://127.0.0.1:18766/
```
