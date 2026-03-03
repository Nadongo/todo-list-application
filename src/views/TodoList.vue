<template>
  <div>
    <h1>todo list</h1>

    <form @submit.prevent="addTodo">
      <el-input placeholder="todo" v-model="todo" />
    </form>

    <el-row :gutter="12">
      <TodoItem
        v-for="(todoItem, index) in todos"
        :key="'todo-' + index"
        :todo="todoItem"
        :index="index"
        @remove-todo-issue="removeTodo"
      />
    </el-row>
  </div>
</template>

<script>
import TodoItem from '@/components/TodoItem.vue'

export default {
  name: 'TodoList',
  components: { TodoItem },

  data() {
    return {
      todo: '',
      todos: []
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
    }
  }
}
</script>