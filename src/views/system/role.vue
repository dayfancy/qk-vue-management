<template>
  <div class="role-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>角色管理</span>
          <el-button type="primary">新增角色</el-button>
        </div>
      </template>
      
      <el-empty description="暂无角色数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.role-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>