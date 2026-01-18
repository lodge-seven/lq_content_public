<template>
  <view class="container">
    <!-- 顶部标题栏 -->
    <view class="header">
      <view class="header-left"></view>
      <view class="header-center">我的</view>
      <view class="header-right"></view>
    </view>
    
    <!-- 个人信息区 -->
    <view class="profile-header">
      <view class="avatar">
        <image 
          src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=100&h=100&fit=crop" 
          mode="aspectFill"
        ></image>
      </view>
      <view class="user-info">
        <view class="user-name">创作者昵称</view>
        <view class="user-id">ID: 10086</view>
      </view>
    </view>

    <!-- 内容统计 -->
    <view class="stats-container">
      <view class="stat-item">
        <view class="stat-value">{{ userStats.novels }}</view>
        <view class="stat-label">小说篇数</view>
      </view>
      <view class="stat-item">
        <view class="stat-value">{{ userStats.images }}</view>
        <view class="stat-label">图片数量</view>
      </view>
      <view class="stat-item">
        <view class="stat-value">{{ userStats.articles }}</view>
        <view class="stat-label">文章篇数</view>
      </view>
    </view>

    <!-- 功能区 -->
    <view class="features-container">
      <!-- 添加内容 -->
      <view class="feature-card" @click="navigateToAddContent">
        <view class="feature-icon add-content">
          <uni-icons type="plus" size="20" color="#3b82f6"></uni-icons>
        </view>
        <view class="feature-label">添加内容</view>
      </view>

      <!-- 我的收藏 -->
      <view class="feature-card">
        <view class="feature-icon favorite">
          <uni-icons type="heart" size="20" color="#ef4444"></uni-icons>
        </view>
        <view class="feature-label">我的收藏</view>
      </view>

      <!-- 设置 -->
      <view class="feature-card" @click="navigateToSettings">
        <view class="feature-icon settings">
          <uni-icons type="gear" size="20" color="#666"></uni-icons>
        </view>
        <view class="feature-label">设置</view>
      </view>
    </view>

    <!-- 版本信息 -->
    <view class="version-info">v1.0</view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      statusBarHeight: 0,
      userStats: {
        novels: 12,
        images: 45,
        articles: 8
      }
    };
  },
  onLoad() {
    // 获取状态栏高度
    this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
  },
  methods: {
    navigateToAddContent() {
      uni.navigateTo({
        url: '/pages/add-content/add-content'
      });
    },
    navigateToSettings() {
      uni.navigateTo({
        url: '/pages/settings/settings'
      });
    }
  }
};
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding-bottom: 60px; /* 为底部导航栏留出空间 */
}

.header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: #fff;
  border-bottom: 1px solid #e5e5e5;
  padding: 12px 16px;
  padding-top: calc(12px + var(--status-bar-height));
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.header-left, .header-right {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.header-center {
  flex: 1;
  text-align: center;
  font-size: 16px;
  color: #333;
  font-weight: 500;
}

.profile-header {
  background-color: #fff;
  padding: 24px;
  border-bottom: 1px solid #e5e5e5;
  display: flex;
  align-items: center;
  gap: 16px;
}

.avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  overflow: hidden;
}

.avatar image {
  width: 100%;
  height: 100%;
}

.user-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.user-name {
  font-size: 20px;
  color: #333;
  font-weight: 500;
}

.user-id {
  font-size: 14px;
  color: #999;
}

.stats-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  padding: 24px;
  background-color: #fff;
  border-bottom: 1px solid #e5e5e5;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.stat-value {
  font-size: 24px;
  color: #333;
  font-weight: 500;
}

.stat-label {
  font-size: 14px;
  color: #999;
}

.features-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
}

.feature-card {
  background-color: #fff;
  border-radius: 8px;
  padding: 16px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s;
}

.feature-card:active {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.feature-icon {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.feature-icon.add-content {
  background-color: #eff6ff;
}

.feature-icon.favorite {
  background-color: #fee2e2;
}

.feature-icon.settings {
  background-color: #f5f5f5;
}

.feature-label {
  font-size: 14px;
  color: #333;
}

.version-info {
  text-align: center;
  padding: 24px;
  font-size: 12px;
  color: #ccc;
}
</style>