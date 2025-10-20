<template>
  <div class="business-public-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>公海池</span>
        </div>
      </template>
      
      <el-empty description="暂无公海数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.business-public-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>