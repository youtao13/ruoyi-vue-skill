# RuoYi-Vue 前端代码编写 AI Skill 指南

## 概述
本Skill用于指导AI模型高效地编写符合RuoYi-Vue规范的前端代码，包括Vue组件、页面、API调用、状态管理等。

## 1. 项目结构理解

### RuoYi-Vue 标准目录结构
```
ruoyi-ui/
├── public/                 # 静态资源
├── src/
│   ├── api/               # API接口层
│   ├── assets/            # 资源文件
│   ├── components/        # 公共组件
│   ├── directive/         # 自定义指令
│   ├── plugins/           # 插件配置
│   ├── router/            # 路由配置
│   ├── store/             # Vuex状态管理
│   ├── utils/             # 工具函数
│   ├── views/             # 页面组件
│   ├── App.vue            # 根组件
│   └── main.js            # 入口文件
├── package.json
└── vue.config.js
```

## 2. Vue 组件编写规范

### 2.1 组件基础结构
```vue
<template>
  <div class="component-container">
    <!-- 模板内容 -->
  </div>
</template>

<script>
export default {
  name: 'ComponentName', // 必须有name属性
  components: {},
  props: {
    // 组件接收的属性
  },
  data() {
    return {
      // 响应式数据
    };
  },
  computed: {},
  watch: {},
  methods: {},
  mounted() {},
  beforeDestroy() {}
};
</script>

<style scoped>
/* 使用scoped避免样式污染 */
</style>
```

### 2.2 命名规范
- 组件文件名：PascalCase (如 UserList.vue)
- 组件name属性：PascalCase
- 方法名：camelCase
- 常量：UPPER_SNAKE_CASE
- 变量：camelCase

## 3. API 调用规范

### 3.1 API 层编写 (src/api/)
```javascript
// api/system/user.js
import request from '@/utils/request'

// 查询用户列表
export function listUser(query) {
  return request({
    url: '/system/user/list',
    method: 'get',
    params: query
  })
}

// 获取用户详情
export function getUser(userId) {
  return request({
    url: '/system/user/' + userId,
    method: 'get'
  })
}

// 新增用户
export function addUser(data) {
  return request({
    url: '/system/user',
    method: 'post',
    data: data
  })
}

// 修改用户
export function updateUser(data) {
  return request({
    url: '/system/user',
    method: 'put',
    data: data
  })
}

// 删除用户
export function delUser(userId) {
  return request({
    url: '/system/user/' + userId,
    method: 'delete'
  })
}
```

### 3.2 在组件中调用API
```javascript
import { listUser, getUser, addUser, updateUser, delUser } from '@/api/system/user'

export default {
  methods: {
    // 获取列表
    getList() {
      this.loading = true
      listUser(this.queryParams).then(response => {
        this.list = response.rows
        this.total = response.total
      }).finally(() => {
        this.loading = false
      })
    },
    
    // 获取详情
    getDetail(id) {
      getUser(id).then(response => {
        this.form = response.data
      })
    }
  }
}
```

## 4. 列表页面编写规范

### 4.1 标准列表页面结构
```vue
<template>
  <div class="app-container">
    <!-- 搜索表单 -->
    <el-form :model="queryParams" ref="queryForm" :inline="true" v-show="showSearch" label-width="68px">
      <el-form-item label="关键词" prop="keywords">
        <el-input v-model="queryParams.keywords" placeholder="请输入关键词" clearable @keyup.enter="handleQuery" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" icon="el-icon-search" @click="handleQuery">查询</el-button>
        <el-button icon="el-icon-refresh" @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 操作按钮 -->
    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" icon="el-icon-plus" @click="handleAdd" v-hasPermi="['system:user:add']">新增</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="success" icon="el-icon-edit" @click="handleEdit" v-hasPermi="['system:user:edit']">修改</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="danger" icon="el-icon-delete" @click="handleDelete" v-hasPermi="['system:user:remove']">删除</el-button>
      </el-col>
    </el-row>

    <!-- 数据表格 -->
    <el-table v-loading="loading" :data="list" @selection-change="handleSelectionChange">
      <el-table-column type="selection" width="50" align="center" />
      <el-table-column prop="id" label="ID" width="80" />
      <el-table-column prop="name" label="名称" />
      <el-table-column label="操作" align="center" width="160">
        <template slot-scope="scope">
          <el-button type="text" @click="handleEdit(scope.row)" v-hasPermi="['system:user:edit']">编辑</el-button>
          <el-button type="text" @click="handleDelete(scope.row)" v-hasPermi="['system:user:remove']">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination v-show="total > 0" :total="total" :page.sync="queryParams.pageNum" :limit.sync="queryParams.pageSize" @pagination="getList" />

    <!-- 新增/编辑对话框 -->
    <el-dialog :title="title" :visible.sync="open" width="500px" @close="cancel">
      <el-form ref="form" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="名称" prop="name">
          <el-input v-model="form.name" placeholder="请输入名称" />
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="cancel">取消</el-button>
        <el-button type="primary" @click="submitForm">确定</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import { listUser, getUser, addUser, updateUser, delUser } from '@/api/system/user'
import Pagination from '@/components/Pagination'

export default {
  name: 'User',
  components: { Pagination },
  data() {
    return {
      loading: false,
      list: [],
      total: 0,
      showSearch: true,
      open: false,
      title: '',
      isAdd: true,
      queryParams: {
        pageNum: 1,
        pageSize: 10,
        keywords: ''
      },
      form: {},
      rules: {
        name: [{ required: true, message: '名称不能为空', trigger: 'blur' }]
      }
    };
  },
  mounted() {
    this.getList();
  },
  methods: {
    getList() {
      this.loading = true;
      listUser(this.queryParams).then(response => {
        this.list = response.rows;
        this.total = response.total;
      }).catch(() => {
        this.$message.error('加载数据失败');
      }).finally(() => {
        this.loading = false;
      });
    },
    handleQuery() {
      this.queryParams.pageNum = 1;
      this.getList();
    },
    resetQuery() {
      this.$refs.queryForm.resetFields();
      this.handleQuery();
    },
    handleAdd() {
      this.form = {};
      this.isAdd = true;
      this.title = '新增';
      this.open = true;
    },
    handleEdit(row) {
      getUser(row.id).then(response => {
        this.form = response.data;
        this.isAdd = false;
        this.title = '编辑';
        this.open = true;
      });
    },
    submitForm() {
      this.$refs.form.validate(valid => {
        if (valid) {
          if (this.isAdd) {
            addUser(this.form).then(() => {
              this.$message.success('新增成功');
              this.open = false;
              this.getList();
            });
          } else {
            updateUser(this.form).then(() => {
              this.$message.success('修改成功');
              this.open = false;
              this.getList();
            });
          }
        }
      });
    },
    handleDelete(row) {
      const ids = row.id || this.ids;
      this.$confirm('是否确认删除?', '警告', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        return delUser(ids);
      }).then(() => {
        this.$message.success('删除成功');
        this.getList();
      });
    },
    handleSelectionChange(selection) {
      this.ids = selection.map(item => item.id).join(',');
    }
  }
};
</script>

<style scoped>
.app-container {
  padding: 20px;
}
</style>
```

## 5. 常用工具函数

### 5.1 时间处理 (utils/datetime.js)
```javascript
import { formatTime, parseTime } from '@/utils/ruoyi'

// 使用内置的时间工具
export function formatDateTime(time) {
  return parseTime(time, '{y}-{m}-{d} {h}:{i}:{s}')
}
```

### 5.2 数据字典处理
```javascript
// 在组件中使用数据字典
import { getDicts } from '@/api/system/dict/data'

export default {
  data() {
    return {
      typeOptions: []
    }
  },
  created() {
    getDicts('sys_user_type').then(response => {
      this.typeOptions = response.data
    })
  }
}
```

## 6. 权限控制

### 6.1 使用权限指令
```vue
<!-- 只有拥有指定权限的用户才能看到 -->
<el-button v-hasPermi="['system:user:add']">新增</el-button>
<el-button v-hasPermi="['system:user:edit']">编辑</el-button>
<el-button v-hasPermi="['system:user:remove']">删除</el-button>

<!-- 角色指令 -->
<div v-hasRole="['admin']">管理员可见</div>
```

### 6.2 在方法中检查权限
```javascript
import { hasPermi, hasRole } from '@/utils/permission'

export default {
  methods: {
    handleDelete(row) {
      if (!hasPermi(['system:user:remove'])) {
        this.$message.error('没有删除权限');
        return;
      }
      // 执行删除操作
    }
  }
}
```

## 7. 表单验证规范

### 7.1 常用验证规则
```javascript
data() {
  return {
    rules: {
      name: [
        { required: true, message: '名称不能为空', trigger: 'blur' },
        { min: 2, max: 50, message: '长度在2到50个字符', trigger: 'blur' }
      ],
      email: [
        { required: true, message: '邮箱不能为空', trigger: 'blur' },
        { type: 'email', message: '邮箱格式不正确', trigger: 'blur' }
      ],
      phone: [
        { required: true, message: '电话不能为空', trigger: 'blur' },
        { pattern: /^1[3|4|5|6|7|8|9]\d{9}$/, message: '手机号格式不正确', trigger: 'blur' }
      ]
    }
  }
}
```

## 8. 状态管理 (Vuex)

### 8.1 模块示例 (store/modules/user.js)
```javascript
const state = {
  userInfo: null,
  isLoggedIn: false
}

const mutations = {
  SET_USER_INFO(state, userInfo) {
    state.userInfo = userInfo
  },
  SET_LOGGED_IN(state, isLoggedIn) {
    state.isLoggedIn = isLoggedIn
  }
}

const actions = {
  getUserInfo({ commit }) {
    return getUserInfo().then(response => {
      commit('SET_USER_INFO', response.data)
      return response
    })
  }
}

export default {
  namespaced: true,
  state,
  mutations,
  actions
}
```

### 8.2 在组件中使用
```javascript
import { mapState, mapActions } from 'vuex'

export default {
  computed: {
    ...mapState('user', ['userInfo', 'isLoggedIn'])
  },
  methods: {
    ...mapActions('user', ['getUserInfo'])
  }
}
```

## 9. 常见模式

### 9.1 加载更多分页
```vue
<el-button @click="handleLoadMore" v-show="hasMore">加载更多</el-button>

<script>
export default {
  data() {
    return {
      list: [],
      pageNum: 1,
      pageSize: 10,
      total: 0,
      hasMore: true
    }
  },
  methods: {
    getList() {
      listData(this.queryParams).then(response => {
        this.list = response.rows
        this.total = response.total
        this.hasMore = this.list.length < this.total
      })
    },
    handleLoadMore() {
      this.pageNum++
      listData(this.queryParams).then(response => {
        this.list = this.list.concat(response.rows)
        this.hasMore = this.list.length < this.total
      })
    }
  }
}
</script>
```

### 9.2 树形结构处理
```javascript
// 将列表转换为树形结构
export function listToTree(list, parentId = 0) {
  const tree = []
  const map = {}
  
  list.forEach(item => {
    map[item.id] = item
    item.children = []
  })
  
  list.forEach(item => {
    if (item.parentId === parentId) {
      tree.push(item)
    } else {
      const parent = map[item.parentId]
      if (parent) {
        parent.children.push(item)
      }
    }
  })
  
  return tree
}
```

## 10. 最佳实践

1. **组件粒度**: 保持组件足够小，便于重用和维护
2. **属性验证**: 始终为props添加type验证
3. **错误处理**: 所有API调用都应有catch来处理错误
4. **加载状态**: 使用loading状态提供用户反馈
5. **响应式**: 使用data中的变量，不要直接修改props
6. **生命周期**: 在beforeDestroy中清理定时器、监听器等
7. **命名一致**: 同一个概念在整个项目中使用相同的名称
8. **注释**: 为复杂逻辑添加清晰的注释
9. **性能**: 使用v-show处理频繁切换，v-if处理条件渲染
10. **测试**: 为重要的业务逻辑编写单元测试

## 11. 调试技巧

### 11.1 Vue DevTools
- 安装Vue DevTools浏览器扩展
- 在Timeline中查看组件更新
- 在Vuex中观察状态变化

### 11.2 console调试
```javascript
// 添加调试信息
console.log('当前状态:', this.queryParams)
console.log('API响应:', response)

// 使用debugger
debugger // 执行到此处会暂停
```

## 12. 常见问题解决

### 问题1: 表单验证不工作
**解决**: 确保form-item的prop属性与rules中的键名一致

### 问题2: 列表数据不更新
**解决**: 使用this.$set()更��数组元素，或使用Vue.set()

### 问题3: 组件状态污染
**解决**: 使用scoped样式，避免全局样式冲突

### 问题4: 性能问题
**解决**: 使用虚拟滚动处理大列表，使用计算属性缓存

---

此Skill应与后端API规范（如RESTful规范）配套使用，确保前后端协调开发。
