<template>
  <div class="log-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>系统日志</span>
        </div>
      </template>
      
      <el-empty description="暂无日志数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.log-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>