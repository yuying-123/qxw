# 上市公司数字化转型指数查询系统

这是一个基于Streamlit的上市公司数字化转型指数查询系统，用户可以查询1999-2023年上市公司的数字化转型指数数据。

## 功能特点

- 支持按股票代码或企业名称搜索
- 支持选择年份查看特定年度数据
- 提供交互式折线图展示指数趋势
- 显示选定公司的详细信息

## 安装和运行

1. 克隆仓库到本地
2. 安装依赖：`pip install -r requirements.txt`
3. 运行应用：`streamlit run digital_index_query_app_simple.py`

## 数据说明

系统使用"历年数字化转型指数汇总.xlsx"作为数据源，包含以下字段：
- 股票代码
- 企业名称
- 年份
- 数字化转型指数

## 技术栈

- Python
- Streamlit
- Pandas
- Plotly

## 部署说明

可以通过Streamlit Cloud部署此应用：
1. 将代码推送到GitHub仓库
2. 登录Streamlit Cloud
3. 连接GitHub仓库
4. 配置部署设置
5. 部署应用