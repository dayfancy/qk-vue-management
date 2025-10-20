<template>
  <div class="course-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>课程管理</span>
          <el-button type="primary">新增课程</el-button>
        </div>
      </template>
      
      <el-empty description="暂无课程数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.course-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>