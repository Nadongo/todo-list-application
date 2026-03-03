<template>
  <div>
    <h1>todo list</h1>

    <form @submit.prevent="addTodo">
      <el-input placeholder="todo" v-model="todo" />
    </form>

    <el-row :gutter="12">
      <!-- Todos -->
      <TodoItem
        v-for="(todoItem, index) in todos"
        :key="'todo-' + index"
        :todo="todoItem"
        :index="index"
        @remove-todo-issue="removeTodo"
      />

      <!-- Issues -->
      <TodoItem
        v-for="(issue, index) in issues"
        :key="'issue-' + issue.id"
        :todo="issue.title"
        :index="index"
        @remove-todo-issue="closeIssue"
      />
    </el-row>
  </div>
</template>

<script>
import axios from 'axios'
import TodoItem from '@/components/TodoItem.vue'

const client = axios.create({
  baseURL: 'https://api.github.com/repos/Nadongo/todo-list-application',
  headers: {
    Accept: 'application/vnd.github.v3+json',
    Authorization: `token ${process.env.VUE_APP_GITHUB_TOKEN}`
  }
})

export default {
  name: 'TodosIssues',
  components: { TodoItem },

  data() {
    return {
      todo: '',
      todos: [],
      issues: []
    }
  },

  methods: {
    addTodo() {
      if (this.todo.trim()) {
        this.todos.push(this.todo)
        this.todo = ''
      }
    },

    removeTodo(index) {
      this.todos.splice(index, 1)
    },

    closeIssue(index) {
      const issue = this.issues[index]

      client.patch(`/issues/${issue.number}`, { state: 'closed' })
        .then(() => {
          this.issues.splice(index, 1)
        })
        .catch(err =>
          console.error('PATCH ERROR:', err.response?.status, err.response?.data)
        )
    },

    getIssues() {
      client.get('/issues')
        .then(res => {
          this.issues = res.data
        })
        .catch(err => console.error('GET ERROR:', err))
    }
  },

  created() {
    this.getIssues()
  }
}
</script>