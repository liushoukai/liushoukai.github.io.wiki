Welcome to the liushoukai.github.io wiki!
```html
<table id="tableGrid" data-grid-template="dataListTpl">
    <thead>
        <tr>
            <th><p1>ID</p1></th>
            <th><p1>项目名称</p1></th>
            <th><p1>压测验收时间</p1></th>
            <th><p1>不删档服时间</p1></th>
            <th><p1>正式上线时间</p1></th>
            <th><p1>产品确认状态</p1></th>
        </tr>
    </thead>
</table>
```
```js
<script type="text/template" id="dataListTpl">
    {{each object as value i}}
    <tr>
        <td>{{ value.projectId}}</td>
        <td><a onclick="showDetail({{ value.projectId}})" >{{ value.gameName}}</a></td>
        <td>{{formatDate value.pressureTestTime}}</td>
        <td>{{formatDate value.persistenceTestTime}}</td>
        <td>{{formatDate value.publishTime}}</td>
        <td>{{if value.status == 0}}
                <a href="/newProject/product/newProject.jspx?projectId={{value.projectId}}">待确认</a>
            {{/if}}
            {{if value.status == 1}}
                引进
            {{/if}}
            {{if value.status == -1}}
                不引进
            {{/if}}
        </td>
    </tr>
    {{/each}}
</script>
```
```js
// 初始化表格组件
var dataGrid = GOP.dataGrid('/newProject/all/listNewProject.do', {}, $('#tableGrid'));
// 手工重新载入表格数据
dataGrid.reloadDataGrid();
```
