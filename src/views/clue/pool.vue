<template>
  <div class="clue-pool-container">
    <el-card class="content-card">
      <template #header>
        <div class="card-header">
          <span>线索池</span>
        </div>
      </template>
      
      <el-empty description="暂无线索数据"></el-empty>
    </el-card>
  </div>
</template>

<script setup>

</script>

<style scoped>
.clue-pool-container {
  padding: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>