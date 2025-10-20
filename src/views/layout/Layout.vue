<template>
  <el-container class="layout-container">
    <!-- 头部 -->
    <el-header height="60px">
      <div class="header-left">
        <img src="/src/assets/logo.png" width="45px"><span class="system-title">轻客管家</span>
      </div>
      <div class="header-right">
        <el-avatar :size="30" src="https://java-ai.oss-cn-beijing.aliyuncs.com/2025/01/1d18e635-0d0a-4950-aef2-3fb97e23ac00.png" />
        <span class="username">小传</span> <span style="color: #fff;">|</span>
        <el-link type="primary" class="logout" underline="never"><el-icon><SwitchButton /></el-icon> &nbsp;退出登录</el-link>
      </div>
    </el-header>
    
    <el-container>
      <!-- 侧边栏 -->
      <el-aside width="200px">
        <el-menu
          router
          :default-active="$route.path"
          class="el-menu-vertical"
          :collapse-transition="false"
        >
          <!-- 首页 -->
          <el-menu-item index="/home">
            <el-icon><House /></el-icon>
            <template #title>首页</template>
          </el-menu-item>
          
          <!-- 线索管理 -->
          <el-sub-menu index="/clue">
            <template #title>
              <el-icon><DocumentCopy /></el-icon>
              <span>线索管理</span>
            </template>
            <el-menu-item index="/clue/list">线索列表</el-menu-item>
            <el-menu-item index="/clue/pool">线索池</el-menu-item>
          </el-sub-menu>
          
          <!-- 商机管理 -->
          <el-sub-menu index="/business">
            <template #title>
              <el-icon><TrendCharts /></el-icon>
              <span>商机管理</span>
            </template>
            <el-menu-item index="/business/list">商机列表</el-menu-item>
            <el-menu-item index="/business/public">公海池</el-menu-item>
          </el-sub-menu>
          
          <!-- 客户管理 -->
          <el-menu-item index="/customer">
            <el-icon><User /></el-icon>
            <template #title>客户管理</template>
          </el-menu-item>
          
          <!-- 资源管理 -->
          <el-sub-menu index="/resource">
            <template #title>
              <el-icon><Management /></el-icon>
              <span>资源管理</span>
            </template>
            <el-menu-item index="/resource/course">课程管理</el-menu-item>
            <el-menu-item index="/resource/activity">活动管理</el-menu-item>
          </el-sub-menu>
          
          <!-- 系统管理 -->
          <el-sub-menu index="/system">
            <template #title>
              <el-icon><Setting /></el-icon>
              <span>系统管理</span>
            </template>
            <el-menu-item index="/system/department">部门管理</el-menu-item>
            <el-menu-item index="/system/role">角色管理</el-menu-item>
            <el-menu-item index="/system/user">用户管理</el-menu-item>
            <el-menu-item index="/system/log">系统日志</el-menu-item>
          </el-sub-menu>
        </el-menu>
      </el-aside>

      <!-- 主要内容区 -->
      <el-main>
        <router-view />
      </el-main>
    </el-container>
  </el-container>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { 
  House, 
  DocumentCopy, 
  TrendCharts, 
  User, 
  Management, 
  Setting, 
  SwitchButton 
} from '@element-plus/icons-vue'

const router = useRouter()

// 页面加载时跳转到首页
onMounted(() => {
  // 如果当前没有路由，跳转到首页
  if (!router.currentRoute.value.path || router.currentRoute.value.path === '/') {
    router.push('/home')
  }
})
</script>

<style scoped>
.layout-container {
  height: 100vh;
}

.el-header {
  background: linear-gradient(90deg, #1890ff 0%, #36cfc9 100%);
  border-bottom: 1px solid #dcdfe6;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

.system-title {
  font-family: 华文隶书;
  font-size: 40px;
  margin: 0;
  color: #fff;  /* 由于背景色变深，文字改为白色 */
}

.username {
  font-size: 16px;
  color: #fff;  /* 用户名也改为白色 */
}

.logout {
  font-size: 16px;
  color: #fff !important;  /* 退出登录链接也改为白色 */
}

.header-right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.username {
  font-size: 16px;
}

.logout {
  font-size: 16px;
}

.el-aside {
  background-color: #fff;
  border-right: 1px solid #dcdfe6;
}

.el-menu {
  border-right: none;
}

.el-main {
  background-color: #f5f7fa;
  padding: 20px;
}
</style>