<template>
  <div>
    <h1>Todo List</h1>
    <form @submit.prevent="addTodo()">
      <el-input placeholder="todo" v-model="todo"></el-input>
    </form>

    <el-row :gutter="12">
      
      <todo-item 
        v-for="(t, index) in todos" 
        :key="`todo-${index}`"
        :todo="t"
        :index="index"
        @close="removeTodo"
      ></todo-item>

      <todo-item 
        v-for="(issue, index) in issues" 
        :key="`issue-${issue.id}`"
        :todo="issue.title"
        :index="index"
        @close="closeIssue"
      ></todo-item>

    </el-row>
  </div>
</template>

<script>
import axios from 'axios';
import TodoItem from '@/components/TodoItem';

const client = axios.create({
  baseURL: `${process.env.VUE_APP_GITHUB_ENDPOINT}`,
  headers: {
    'Authorization': `token ${process.env.VUE_APP_GITHUB_TOKEN}`,
    'Accept': 'application/vnd.github.v3+json',
    'Content-Type': 'application/json',
  },
});

export default {
  name: 'TodosIssues',
  components: {
    TodoItem
  },
  data() {
    return {
      todo: '',
      todos: [],
      issues: []
    }
  },
  methods: {
    addTodo() {
      if (!this.todo) return;
      this.todos.push(this.todo);
      this.todo = '';
    },
    removeTodo(index) {
      this.todos.splice(index, 1);
    },
    closeIssue(index) {
      const target = this.issues[index];
      client.patch(`/issues/${target.number}`, {
        state: 'closed'
      })
      .then(() => {
        this.issues.splice(index, 1);
      })
    },
    getIssues() {
      client.get('/issues')
        .then((res) => {
          this.issues = res.data;
        })
    }
  },
  created() {
    this.getIssues();
  }
}
</script>