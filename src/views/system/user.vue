<template>
  <div class="user-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>用户管理</span>
          <el-button type="primary">新增用户</el-button>
        </div>
      </template>
      
      <el-empty description="暂无用户数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.user-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>