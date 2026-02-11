<template>
  <div>
    <h1>Issue List</h1>
    <el-button type="success" @click="getIssues()">Get Issues</el-button>

    <el-row :gutter="12">
      <el-col :span="12" v-for="(issue, index) in issues" :key="issue.id">
        
        <el-card class="box-card" shadow="hover" style="margin: 5px 0;">
          <el-row :gutter="12">
            <el-col :span="21">{{ issue.title }}</el-col>
            <el-col :span="3">
              <el-button 
                @click="closeIssue(index)" 
                type="success" 
                icon="el-icon-check" 
                circle>
              </el-button>
            </el-col>
          </el-row>
        </el-card>

      </el-col>
    </el-row>
  </div>
</template>

<script>
import axios from 'axios';

const client = axios.create({
  // Make sure this matches your .env.local variable name exactly
  baseURL: 'https://api.github.com/repos/diveintocode-corp/vue_seriese_api', 
  headers: {
    'Accept': 'application/vnd.github.v3+json',
    'Content-Type': 'application/json',
    'Authorization': `token ${process.env.VUE_APP_GITHUB_TOKEN}`
  },
});

export default {
  name: 'IssueList',
  data() {
    return {
      issues: []
    }
  },
  methods: {
        getIssues() {
            client.get('/issues')
                .then((res) => {
                    this.issues = res.data;
            })
        },
        // Newly created method
        closeIssue(index){
            const target = this.issues[index] // --3
            client.patch(`/issues/${target.number}`, // --4
                    {
                        state: 'closed' // --5
                    },
                )
                .then(() => {
                    this.issues.splice(index, 1) // --6
            })
        },
    },
    created() {
    console.log('Component created! Fetching data...');
    this.getIssues(); // Automate the button click
  }
}
</script>