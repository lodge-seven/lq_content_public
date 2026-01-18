<template>
  <view class="container" @click="toggleControls">
    <!-- 小说详情 -->
    <template v-if="contentData.type === 'novel'">
      <!-- 顶部控制栏 -->
      <view 
        class="novel-header" 
        :class="{ 'hidden': !showControls }"
        @click.stop
      >
        <view class="header-left" @click="navigateBack">
          <uni-icons type="left" size="20" color="#666"></uni-icons>
        </view>
        <view class="header-center">{{ contentData.title }}</view>
        <view class="header-right" @click="toggleBookmark">
          <uni-icons 
            :type="isBookmarked ? 'star-filled' : 'star'" 
            size="20" 
            :color="isBookmarked ? '#3b82f6' : '#666'"
          ></uni-icons>
        </view>
      </view>

      <!-- 小说内容 -->
      <view class="novel-content">
        <view class="novel-title">{{ contentData.title }}</view>
        <view class="novel-author">作者：{{ contentData.author }}</view>
        <view class="novel-text">{{ contentData.content }}</view>
      </view>
    </template>

    <!-- 图片详情 -->
    <template v-else-if="contentData.type === 'image'">
      <!-- 返回按钮 -->
      <view 
        class="image-back-btn" 
        :class="{ 'hidden': !showControls }"
        @click.stop="navigateBack"
      >
        <uni-icons type="left" size="20" color="#fff"></uni-icons>
      </view>

      <!-- 图片展示 -->
      <view class="image-container">
        <image 
          :src="contentData.images[currentImageIndex]" 
          mode="aspectFill"
          class="image"
        ></image>

        <!-- 左右切换按钮 -->
        <template v-if="contentData.images.length > 1">
          <view 
            class="image-nav-btn left" 
            :class="{ 'hidden': !showControls }"
            @click.stop="prevImage"
          >
            <uni-icons type="left" size="24" color="#fff"></uni-icons>
          </view>
          <view 
            class="image-nav-btn right" 
            :class="{ 'hidden': !showControls }"
            @click.stop="nextImage"
          >
            <uni-icons type="right" size="24" color="#fff"></uni-icons>
          </view>

          <!-- 图片指示器 -->
          <view 
            class="image-indicator" 
            :class="{ 'hidden': !showControls }"
          >
            {{ currentImageIndex + 1 }} / {{ contentData.images.length }}
          </view>
        </template>
      </view>

      <!-- 操作按钮 -->
      <view 
        class="image-actions" 
        :class="{ 'hidden': !showControls }"
        @click.stop
      >
        <button class="action-btn" @click="downloadImage">
          <uni-icons type="download" size="16" color="#fff"></uni-icons>
          下载
        </button>
        <button class="action-btn" @click="toggleBookmark">
          <uni-icons 
            :type="isBookmarked ? 'star-filled' : 'star'" 
            size="16" 
            :color="isBookmarked ? '#fff' : '#fff'"
          ></uni-icons>
        </button>
      </view>
    </template>

    <!-- 文章详情 -->
    <template v-else-if="contentData.type === 'article'">
      <!-- 顶部控制栏 -->
      <view class="article-header" @click.stop>
        <view class="header-left" @click="navigateBack">
          <uni-icons type="left" size="20" color="#666"></uni-icons>
        </view>
        <view class="header-center">{{ contentData.title }}</view>
        <view class="header-right" @click="toggleBookmark">
          <uni-icons 
            :type="isBookmarked ? 'star-filled' : 'star'" 
            size="20" 
            :color="isBookmarked ? '#3b82f6' : '#666'"
          ></uni-icons>
        </view>
      </view>

      <!-- 文章内容 -->
      <view class="article-content">
        <view class="article-title">{{ contentData.title }}</view>
        <view class="article-time">{{ contentData.publishTime }}</view>
        <view class="article-text">
          <view v-for="(paragraph, index) in articleParagraphs" :key="index" class="article-paragraph">
            {{ paragraph }}
          </view>
        </view>
      </view>
    </template>
  </view>
</template>

<script>
export default {
  data() {
    return {
      contentId: 0,
      isBookmarked: false,
      showControls: true,
      currentImageIndex: 0,
      statusBarHeight: 0,
      contentData: {
        type: 'novel',
        title: '',
        author: '',
        content: '',
        images: [],
        publishTime: ''
      }
    };
  },
  onLoad(options) {
    // 获取状态栏高度
    this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
    this.contentId = parseInt(options.contentId) || 1;
    this.loadContentData();
  },
  computed: {
    articleParagraphs() {
      if (this.contentData.type === 'article' && this.contentData.content) {
        return this.contentData.content.split('\n\n');
      }
      return [];
    }
  },
  methods: {
    loadContentData() {
      // 模拟数据 - 根据contentId获取对应内容
      if (this.contentId <= 4) {
        // 小说内容
        this.contentData = {
          type: 'novel',
          title: '星际旅行记',
          author: '你',
          content: `第一章 启程\n\n那是一个寻常的夏日午后，我坐在图书馆靠窗的位置，阳光透过百叶窗洒在桌面上。手边是一本关于星际探索的科幻小说，我沉浸其中，幻想着有朝一日能够踏上星辰大海的征途。\n\n突然，窗外传来一阵刺耳的警报声。我抬起头，只见天空中出现了一个巨大的光球，它缓缓下降，散发着诡异的蓝光。周围的人们纷纷停下脚步，惊恐地望着天空。\n\n我知道，我的生活即将发生翻天覆地的变化。这不是演习，也不是什么自然现象。这是第一次接触——人类与外星文明的第一次接触。\n\n光球越来越近，最终在城市中心广场降落。我放下书，毫不犹豫地冲出了图书馆。我必须亲眼见证这历史性的一刻。\n\n当我赶到广场时，已经聚集了数千人。军队也已经到达，将光球团团围住。但没有人敢轻举妄动。我们都在等待，等待那扇未知之门的开启。\n\n突然，光球表面出现了一道裂缝，随即扩大成一扇门。一个身影从中走出，他穿着银白色的紧身服，头戴透明的护罩。他举起手，做出了一个友好的手势。\n\n"我们来自遥远的星系，"他的声音通过某种装置传入每个人的耳中，"我们带着和平而来，希望能与你们分享知识，共同探索宇宙的奥秘。"\n\n这一天，地球历史翻开了新的篇章。而我，一个普通的大学生，也即将踏上一段难以想象的冒险之旅...`,
          images: [],
          publishTime: ''
        };
      } else if (this.contentId <= 10) {
        // 图片内容
        this.contentData = {
          type: 'image',
          title: '',
          author: '',
          content: '',
          images: [
            'https://images.unsplash.com/photo-1614741118887-7a4ee193a5fa?w=800&h=1200&fit=crop',
            'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=800&h=1200&fit=crop',
            'https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=800&h=1200&fit=crop'
          ],
          publishTime: ''
        };
      } else {
        // 文章内容
        this.contentData = {
          type: 'article',
          title: '如何提高写作效率：10个实用技巧',
          author: '',
          content: `写作是一门艺术，也是一门技术。在这篇文章中，我将分享我多年来总结的10个写作技巧，希望能帮助你提高写作效率。\n\n## 1. 制定明确的写作计划\n\n在开始写作之前，花几分钟时间规划你的内容结构。列出主要观点，确定文章的逻辑顺序。这样可以避免写作过程中的迷失方向。\n\n## 2. 设定专注时间\n\n选择一天中精力最充沛的时段进行写作。关闭所有干扰源，包括手机通知、社交媒体等。使用番茄工作法，每25分钟专注写作，然后休息5分钟。\n\n## 3. 先写后改\n\n不要在初稿阶段就追求完美。先把想法快速记录下来，不要担心语法、拼写或措辞。完成初稿后，再进行润色和修改。\n\n## 4. 建立写作习惯\n\n每天在固定时间写作，即使只写500字也好。习惯的力量会让写作变得更加自然和轻松。\n\n## 5. 阅读优秀作品\n\n多阅读优秀的文章和书籍，学习别人的写作技巧和表达方式。好的输入才能产生好的输出。\n\n## 6. 使用写作工具\n\n善用各种写作工具，如语法检查器、思维导图软件等。这些工具可以帮助你提高效率，减少错误。\n\n## 7. 收集素材\n\n建立自己的素材库，随时记录灵感、有趣的观点、精彩的语句等。写作时可以随时调用这些素材。\n\n## 8. 简化语言\n\n使用简洁明了的语言表达观点。避免冗长复杂的句子，让读者能够轻松理解你的意思。\n\n## 9. 获取反馈\n\n将作品分享给朋友或读者，听取他们的意见。不同的视角可以帮助你发现问题，改进作品。\n\n## 10. 持续练习\n\n写作能力需要通过不断练习来提升。不要害怕失败，每一次写作都是一次进步的机会。\n\n以上就是我总结的10个写作技巧。希望这些建议能对你有所帮助。记住，成为一个优秀的写作者需要时间和耐心，但只要坚持练习，你一定能够取得进步。`,
          images: [],
          publishTime: '1小时前'
        };
      }
    },
    toggleControls() {
      this.showControls = !this.showControls;
    },
    navigateBack() {
      uni.navigateBack();
    },
    toggleBookmark() {
      this.isBookmarked = !this.isBookmarked;
      uni.showToast({
        title: this.isBookmarked ? '收藏成功' : '取消收藏',
        icon: 'success',
        duration: 1500
      });
    },
    prevImage() {
      this.currentImageIndex = this.currentImageIndex > 0 
        ? this.currentImageIndex - 1 
        : this.contentData.images.length - 1;
    },
    nextImage() {
      this.currentImageIndex = this.currentImageIndex < this.contentData.images.length - 1 
        ? this.currentImageIndex + 1 
        : 0;
    },
    downloadImage() {
      uni.showToast({
        title: '下载功能开发中',
        icon: 'none',
        duration: 1500
      });
    }
  }
};
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #fff;
  position: relative;
}

/* 小说样式 */
.novel-header {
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
  transition: transform 0.3s;
}

.novel-header.hidden {
  transform: translateY(-100%);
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

.novel-content {
  padding: 24px 16px;
}

.novel-title {
  font-size: 20px;
  color: #333;
  font-weight: 500;
  margin-bottom: 8px;
  text-align: center;
}

.novel-author {
  font-size: 14px;
  color: #999;
  margin-bottom: 24px;
  text-align: center;
}

.novel-text {
  font-size: 14px;
  color: #333;
  line-height: 1.8;
  white-space: pre-wrap;
}

/* 图片样式 */
.image-back-btn {
  position: absolute;
  top: 16px;
  left: 16px;
  width: 40px;
  height: 40px;
  background-color: rgba(0, 0, 0, 0.5);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  transition: opacity 0.3s;
}

.image-container {
  width: 100%;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #000;
  position: relative;
}

.image {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.image-nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 40px;
  height: 40px;
  background-color: rgba(0, 0, 0, 0.5);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  transition: opacity 0.3s;
}

.image-nav-btn.left {
  left: 16px;
}

.image-nav-btn.right {
  right: 16px;
}

.image-indicator {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background-color: rgba(0, 0, 0, 0.5);
  color: #fff;
  font-size: 12px;
  padding: 4px 12px;
  border-radius: 12px;
  z-index: 10;
  transition: opacity 0.3s;
}

.image-actions {
  position: absolute;
  bottom: 20px;
  right: 16px;
  display: flex;
  gap: 12px;
  z-index: 10;
  transition: opacity 0.3s;
}

.action-btn {
  display: flex;
  align-items: center;
  gap: 4px;
  background-color: rgba(0, 0, 0, 0.5);
  color: #fff;
  font-size: 12px;
  padding: 6px 12px;
  border-radius: 20px;
  border: none;
}

.action-btn uni-icons {
  margin-right: 4px;
}

/* 文章样式 */
.article-header {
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

.article-header .header-left, .article-header .header-right {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.article-header .header-center {
  flex: 1;
  text-align: center;
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.article-content {
  padding: 24px 16px;
}

.article-title {
  font-size: 20px;
  color: #333;
  font-weight: 500;
  margin-bottom: 12px;
  line-height: 1.3;
}

.article-time {
  font-size: 12px;
  color: #999;
  margin-bottom: 24px;
}

.article-text {
  font-size: 14px;
  color: #333;
  line-height: 1.8;
}

.article-paragraph {
  margin-bottom: 16px;
}

/* 公共样式 */
.hidden {
  opacity: 0;
  pointer-events: none;
}
</style>