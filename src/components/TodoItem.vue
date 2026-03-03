<template>
  <el-col :span="12">
    <el-card class="box-card" shadow="hover" style="margin: 5px 0;">
      <el-row :gutter="12">
        <el-col :span="21">
          {{ todo }}
        </el-col>
        <el-col :span="3">
          <el-button
            circle
            icon="el-icon-check"
            type="success"
            @click="$emit('remove-todo-issue', index)"
          />
        </el-col>
      </el-row>
    </el-card>
  </el-col>
</template>

<script>
export default {
  name: 'TodoItem',
  props: {
    todo: {
      type: String,
      required: true
    },
    index: {
      type: Number,
      required: true
    }
  }
}
</script>