<template>
  <div class="business-list-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>商机列表</span>
          <el-button type="primary">新增商机</el-button>
        </div>
      </template>
      
      <el-empty description="暂无商机数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.business-list-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>