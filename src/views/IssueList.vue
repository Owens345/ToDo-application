<template>
  <div>
    <h1>
      issue list
    </h1>
    <el-button @click="getIssues()" type="success">
      Get Issue
    </el-button>
    <el-row :gutter="12">
      <el-col :key="issue.id" :span="12" v-for="issue in issues">
        <el-card class="box-card" shadow="hover" style="margin: 5px 0;">
          <el-row :gutter="12">
            <el-col :span="21">
              {{ issue.title }}
            </el-col>
            <el-col :span="3">
              <el-button @click="closeIssue(issue.number)" circle="" icon="el-icon-check" type="success">
              </el-button>
            </el-col>
          </el-row>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>
<script>
import axios from "axios";

const client = axios.create({
  baseURL: `${process.env.VUE_APP_GITHUB_ENDPOINT}`,
  headers: {
    Accept: "application/vnd.github.v3+json",
    "Content-Type": "application/json",
    Authorization: `token ${process.env.VUE_APP_GITHUB_TOKEN}`,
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

        closeIssue(number){
            client.patch(`/issues/${number}`,
                    {
                        state: 'closed'
                    },
                )
                .then(() => {
                    this.issues.some((v, i) => {
                        if(v.number == number) this.issues.splice(i, 1);
                    })
            })
        }
    },
    created() {
        this.getIssues();
    }
}
</script>