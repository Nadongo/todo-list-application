<template>
  <div>
    <h1>issue list</h1>

    <el-button type="success" @click="getIssues">
      Get Issue
    </el-button>

    <el-row :gutter="12">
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
  name: 'IssueList',
  components: { TodoItem },

  data() {
    return {
      issues: []
    }
  },

  methods: {
    getIssues() {
      client.get('/issues')
        .then(res => {
          this.issues = res.data
        })
        .catch(err => console.error('GET ERROR:', err))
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
    }
  },

  created() {
    this.getIssues()
  }
}
</script>