# UI Components

[控件设计偏好](CONTROL_PREFERENCES.md) · 布局、表单、列表、主题与交互状态

## WorkspaceList

将整个 `list/` 复制到项目静态目录。使用支持 dialog 和 Popover API 的现代浏览器，通过 HTTP 加载，无需安装依赖。示例假定页面与 list 目录同级。

```html
<link rel="stylesheet" href="./list/style.css">
<div id="people"></div>
<script type="module">
  import { WorkspaceList } from './list/index.js';

  const list = new WorkspaceList(document.querySelector('#people'), {
    label: '人员名单',
    title: '人员',
    key: row => row.id,
    pageSize: 15,
    columns: [
      { label: '姓名', value: row => row.name },
      { label: '部门', value: row => row.team }
    ],
    search: {
      label: '搜索姓名',
      match: (row, query) => row.name.toLocaleLowerCase().includes(query)
    },
    filters: [
      { label: '全部' },
      { label: '设计', match: row => row.team === '设计' }
    ],
    sorts: [
      { label: '原始顺序' },
      { label: '按姓名', compare: (a, b) => a.name.localeCompare(b.name, 'zh') }
    ]
  });
  list.setItems([{ id: 1, name: '林青', team: '设计' }]);
</script>
```

每行需要唯一且稳定的键。调用 `setItems(rows)` 刷新数据并保留有效选择，切换数据集时传入 `setItems(rows, true)` 重置视图。

列可用 `render(row, number)` 返回 DOM 节点。工具栏操作传入 `actions`，行菜单传入 `rowActions`，每项包含 `label` 和 `run`，行操作会收到当前行。

提供 `onDelete(rows)` 后显示管理入口。确认删除后组件传入当前筛选范围内跨页选中的行。回调应返回成功删除的键数组或对应的 Promise。可通过 `onError(error)` 展示错误。
