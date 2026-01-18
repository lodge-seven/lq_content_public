<template>
  <view class="container">
    <!-- 顶部控制栏 -->
    <view class="header" @click.stop>
      <view class="header-left" @click="navigateBack">
        <uni-icons type="left" size="20" color="#666"></uni-icons>
      </view>
      <view class="header-center">设置</view>
      <view class="header-right"></view>
    </view>

    <!-- 设置选项 -->
    <view class="settings-container">
      <!-- 清除缓存 -->
      <view class="setting-item" @click="handleClearCache">
        <view class="setting-icon clear-cache">
          <uni-icons type="trash" size="20" color="#ef4444"></uni-icons>
        </view>
        <view class="setting-label">清除缓存</view>
      </view>

      <!-- 关于 -->
      <view class="setting-item" @click="showAbout">
        <view class="setting-icon about">
          <uni-icons type="info" size="20" color="#3b82f6"></uni-icons>
        </view>
        <view class="setting-info">
          <view class="setting-label">关于</view>
          <view class="setting-detail">版本 v1.0</view>
        </view>
      </view>

      <!-- 退出登录 -->
      <view class="setting-item" @click="handleLogout">
        <view class="setting-icon logout">
          <uni-icons type="arrow-right-circle" size="20" color="#666"></uni-icons>
        </view>
        <view class="setting-label">退出登录</view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      statusBarHeight: 0
    };
  },
  onLoad() {
    // 获取状态栏高度
    this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
  },
  methods: {
    navigateBack() {
      uni.navigateBack();
    },
    handleClearCache() {
      uni.showModal({
        title: '提示',
        content: '确定要清除缓存吗？',
        success: (res) => {
          if (res.confirm) {
            uni.showToast({
              title: '缓存已清除',
              icon: 'success',
              duration: 1500
            });
          }
        }
      });
    },
    showAbout() {
      uni.showModal({
        title: '关于',
        content: '版本 v1.0\n\n内容发布小程序\n\n© 2026',
        showCancel: false,
        confirmText: '确定'
      });
    },
    handleLogout() {
      uni.showModal({
        title: '提示',
        content: '确定要退出登录吗？',
        success: (res) => {
          if (res.confirm) {
            uni.showToast({
              title: '已退出登录',
              icon: 'success',
              duration: 1500
            });
            // 退出登录后跳转到首页
            setTimeout(() => {
              uni.reLaunch({
                url: '/pages/home/home'
              });
            }, 1500);
          }
        }
      });
    }
  }
};
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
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
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.settings-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
}

.setting-item {
  background-color: #fff;
  border-radius: 8px;
  padding: 16px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s;
}

.setting-item:active {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.setting-icon {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.setting-icon.clear-cache {
  background-color: #fee2e2;
}

.setting-icon.about {
  background-color: #eff6ff;
}

.setting-icon.logout {
  background-color: #f5f5f5;
}

.setting-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.setting-label {
  font-size: 14px;
  color: #333;
}

.setting-detail {
  font-size: 12px;
  color: #999;
}
</style>