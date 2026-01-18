<template>
  <view class="container">
    <!-- 顶部搜索栏 + 标题 + 个人中心 -->
    <view class="header">
      <view class="header-title">首页</view>
      <view class="search-container">
        <uni-icons type="search" size="16" color="#999" class="search-icon"></uni-icons>
        <input 
          type="text" 
          placeholder="搜索内容" 
          v-model="searchQuery" 
          class="search-input"
        />
      </view>
      <view class="avatar" @click="navigateToProfile">
        <image 
          src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=100&h=100&fit=crop" 
          mode="aspectFill"
        ></image>
      </view>
    </view>

    <!-- 分类Tab -->
    <view class="tab-container">
      <view 
        v-for="tab in tabs" 
        :key="tab.value"
        class="tab-item"
        :class="{ 'active': activeTab === tab.value }"
        @click="activeTab = tab.value"
      >
        {{ tab.label }}
      </view>
    </view>

    <!-- 内容列表 -->
    <view class="content-list">
      <template v-if="filteredContent.length === 0">
        <view class="empty">暂无内容</view>
      </template>
      <template v-else>
        <!-- 小说列表 -->
        <view v-if="activeTab === 'novel'" class="novel-list">
          <view 
            v-for="content in filteredContent" 
            :key="content.id"
            class="novel-item"
            @click="navigateToDetail(content.id)"
          >
            <image :src="content.cover" mode="aspectFill" class="novel-cover"></image>
            <view class="novel-info">
              <view class="novel-title">{{ content.title }}</view>
              <view class="novel-word-count">{{ content.wordCount }}</view>
            </view>
            <view class="novel-update-time">{{ content.lastUpdate }}</view>
          </view>
        </view>

        <!-- 图片列表 -->
        <view v-if="activeTab === 'image'" class="image-grid">
          <view 
            v-for="content in filteredContent" 
            :key="content.id"
            class="image-item"
            @click="navigateToDetail(content.id)"
          >
            <image :src="content.thumbnail" mode="aspectFill" class="image-thumbnail"></image>
            <view class="image-tags">
              <view 
                v-for="(tag, index) in content.tags" 
                :key="index"
                class="tag"
              >
                {{ tag }}
              </view>
            </view>
          </view>
        </view>

        <!-- 文章列表 -->
        <view v-if="activeTab === 'article'" class="article-list">
          <view 
            v-for="content in filteredContent" 
            :key="content.id"
            class="article-item"
            @click="navigateToDetail(content.id)"
          >
            <view class="article-title">{{ content.title }}</view>
            <view class="article-excerpt">{{ content.excerpt }}</view>
            <view class="article-time">{{ content.publishTime }}</view>
          </view>
        </view>
      </template>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      activeTab: 'novel',
      searchQuery: '',
      statusBarHeight: 0,
      tabs: [
        { label: '小说', value: 'novel' },
        { label: '图片', value: 'image' },
        { label: '文章', value: 'article' }
      ],
      novels: [
        {
          id: 1,
          type: 'novel',
          title: '星际旅行记',
          cover: 'https://images.unsplash.com/photo-1419242902214-272b3f66ee7a?w=200&h=280&fit=crop',
          wordCount: '12.5万字',
          lastUpdate: '2小时前'
        },
        {
          id: 2,
          type: 'novel',
          title: '都市修仙传',
          cover: 'https://images.unsplash.com/photo-1543002588-bfa74002ed7e?w=200&h=280&fit=crop',
          wordCount: '8.3万字',
          lastUpdate: '5小时前'
        },
        {
          id: 3,
          type: 'novel',
          title: '重生之商业帝国',
          cover: 'https://images.unsplash.com/photo-1532012197267-da84d127e765?w=200&h=280&fit=crop',
          wordCount: '15.7万字',
          lastUpdate: '昨天'
        },
        {
          id: 4,
          type: 'novel',
          title: '异界大冒险',
          cover: 'https://images.unsplash.com/photo-1589998059171-988d887df646?w=200&h=280&fit=crop',
          wordCount: '6.2万字',
          lastUpdate: '3天前'
        }
      ],
      images: [
        {
          id: 5,
          type: 'image',
          thumbnail: 'https://images.unsplash.com/photo-1614741118887-7a4ee193a5fa?w=300&h=300&fit=crop',
          tags: ['AI生成']
        },
        {
          id: 6,
          type: 'image',
          thumbnail: 'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=300&h=300&fit=crop',
          tags: ['AI生成', '风景']
        },
        {
          id: 7,
          type: 'image',
          thumbnail: 'https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=300&h=300&fit=crop',
          tags: ['人物']
        },
        {
          id: 8,
          type: 'image',
          thumbnail: 'https://images.unsplash.com/photo-1524995997946-a1c2e315a42f?w=300&h=300&fit=crop',
          tags: ['AI生成', '科幻']
        },
        {
          id: 9,
          type: 'image',
          thumbnail: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=300&h=300&fit=crop',
          tags: ['建筑']
        },
        {
          id: 10,
          type: 'image',
          thumbnail: 'https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=300&h=300&fit=crop',
          tags: ['AI生成', '抽象']
        }
      ],
      articles: [
        {
          id: 11,
          type: 'article',
          title: '如何提高写作效率：10个实用技巧',
          excerpt: '写作是一门艺术，也是一门技术。在这篇文章中，我将分享我多年来总结的10个写作技巧...',
          publishTime: '1小时前'
        },
        {
          id: 12,
          type: 'article',
          title: 'AI时代的内容创作：机遇与挑战',
          excerpt: '随着人工智能技术的快速发展，内容创作领域正在经历一场深刻的变革。本文将探讨...',
          publishTime: '4小时前'
        },
        {
          id: 13,
          type: 'article',
          title: '我的自媒体创业之路：从0到100万粉丝',
          excerpt: '回顾这三年的自媒体创业历程，有太多的故事想要分享。从最初的迷茫到现在的从容...',
          publishTime: '昨天'
        },
        {
          id: 14,
          type: 'article',
          title: '小说创作技巧：如何构建吸引人的故事情节',
          excerpt: '一个好的故事情节是小说成功的关键。在这篇文章中，我将分享我在小说创作中...',
          publishTime: '2天前'
        }
      ]
    };
  },
  computed: {
    currentContent() {
      switch (this.activeTab) {
        case 'novel':
          return this.novels;
        case 'image':
          return this.images;
        case 'article':
          return this.articles;
        default:
          return this.novels;
      }
    },
    filteredContent() {
      if (!this.searchQuery) return this.currentContent;
      return this.currentContent.filter(content => {
        if (content.type === 'novel' || content.type === 'article') {
          return content.title.toLowerCase().includes(this.searchQuery.toLowerCase());
        }
        return true;
      });
    }
  },
  onLoad() {
    // 获取状态栏高度
    this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
  },
  methods: {
    navigateToProfile() {
      uni.navigateTo({
        url: '/pages/profile/profile'
      });
    },
    navigateToDetail(contentId) {
      uni.navigateTo({
        url: `/pages/detail/detail?contentId=${contentId}`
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
  display: flex;
  align-items: center;
  padding: 12px 16px;
  padding-top: calc(12px + var(--status-bar-height));
  background-color: #fff;
  border-bottom: 1px solid #e5e5e5;
  gap: 12px;
}

.header-title {
  font-size: 16px;
  font-weight: 500;
  color: #333;
  width: 80px;
  text-align: center;
}

.search-container {
  flex: 1;
  position: relative;
  background-color: #f5f5f5;
  border-radius: 20px;
  height: 36px;
  display: flex;
  align-items: center;
  padding: 0 12px;
}

.search-icon {
  margin-right: 8px;
}

.search-input {
  flex: 1;
  height: 100%;
  border: none;
  background: transparent;
  font-size: 14px;
  color: #333;
}

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  overflow: hidden;
}

.avatar image {
  width: 100%;
  height: 100%;
}

.tab-container {
  display: flex;
  background-color: #fff;
  border-bottom: 1px solid #e5e5e5;
  padding: 0 16px;
}

.tab-item {
  flex: 1;
  text-align: center;
  padding: 12px 0;
  font-size: 14px;
  color: #666;
  position: relative;
}

.tab-item.active {
  color: #3b82f6;
  font-weight: 500;
}

.tab-item.active::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 2px;
  background-color: #3b82f6;
  border-radius: 1px;
}

.content-list {
  padding: 16px;
}

.empty {
  text-align: center;
  padding: 48px 0;
  color: #999;
  font-size: 14px;
}

/* 小说列表 */
.novel-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.novel-item {
  display: flex;
  align-items: center;
  background-color: #fff;
  border-radius: 8px;
  padding: 12px;
  gap: 12px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s;
}

.novel-item:active {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.novel-cover {
  width: 80px;
  height: 112px;
  border-radius: 6px;
}

.novel-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.novel-title {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  line-height: 1.3;
}

.novel-word-count {
  font-size: 12px;
  color: #999;
}

.novel-update-time {
  font-size: 12px;
  color: #ccc;
}

/* 图片列表 */
.image-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.image-item {
  background-color: #fff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s;
}

.image-item:active {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.image-thumbnail {
  width: 100%;
  height: 160px;
}

.image-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  padding: 8px;
}

.tag {
  background-color: #f5f5f5;
  color: #666;
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 10px;
}

/* 文章列表 */
.article-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.article-item {
  background-color: #fff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s;
}

.article-item:active {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.article-title {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  margin-bottom: 8px;
  line-height: 1.3;
}

.article-excerpt {
  font-size: 12px;
  color: #666;
  margin-bottom: 12px;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.article-time {
  font-size: 12px;
  color: #ccc;
}
</style>