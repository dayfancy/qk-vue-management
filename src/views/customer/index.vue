<template>
  <div class="customer-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>客户管理</span>
          <el-button type="primary">新增客户</el-button>
        </div>
      </template>
      
      <el-empty description="暂无客户数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.customer-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>