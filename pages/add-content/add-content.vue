<template>
  <view class="container">
    <!-- 顶部控制栏 -->
    <view class="header" @click.stop>
      <view class="header-left" @click="handleCancel">
        <uni-icons type="left" size="20" color="#666"></uni-icons>
      </view>
      <view class="header-center">添加内容</view>
      <view class="header-right"></view>
    </view>

    <!-- 内容类型选择 -->
    <view class="content-type-selector">
      <view 
        v-for="type in contentTypes" 
        :key="type.value"
        class="type-item"
        :class="{ 'active': contentType === type.value }"
        @click="contentType = type.value"
      >
        {{ type.label }}
      </view>
    </view>

    <!-- 表单内容 -->
    <view class="form-container">
      <!-- 小说表单 -->
      <template v-if="contentType === 'novel'">
        <!-- 标题 -->
        <view class="form-item">
          <view class="form-label">标题</view>
          <input 
            type="text" 
            placeholder="输入小说标题" 
            v-model="title" 
            class="form-input"
          />
        </view>

        <!-- 封面图 -->
        <view class="form-item">
          <view class="form-label">封面图</view>
          <view 
            class="upload-area" 
            @click="triggerFileInput('cover')"
          >
            <uni-icons type="upload" size="32" color="#999"></uni-icons>
            <view class="upload-text">点击上传封面图片</view>
            <input 
              type="file" 
              accept="image/*" 
              class="file-input" 
              id="coverInput"
              @change="handleFileChange"
            />
          </view>
          <view v-if="coverFile" class="preview-image-container">
            <image :src="coverFile" mode="aspectFill" class="preview-image"></image>
          </view>
        </view>

        <!-- 正文 -->
        <view class="form-item">
          <view class="form-label">正文</view>
          <textarea 
            placeholder="输入小说内容（支持分段）" 
            v-model="content" 
            class="form-textarea"
          ></textarea>
        </view>
      </template>

      <!-- 图片表单 -->
      <template v-else-if="contentType === 'image'">
        <!-- 图片上传 -->
        <view class="form-item">
          <view class="form-label">图片上传</view>
          <view 
            class="upload-area large" 
            @click="triggerFileInput('image')"
          >
            <uni-icons type="upload" size="48" color="#999"></uni-icons>
            <view class="upload-text large">点击上传图片</view>
            <view class="upload-hint">支持 JPG、PNG 格式</view>
            <input 
              type="file" 
              accept="image/*" 
              class="file-input" 
              id="imageInput"
              @change="handleFileChange"
            />
          </view>
          <view v-if="coverFile" class="preview-image-container large">
            <image :src="coverFile" mode="aspectFill" class="preview-image large"></image>
          </view>
        </view>

        <!-- 标签 -->
        <view class="form-item">
          <view class="form-label">标签（选填）</view>
          <input 
            type="text" 
            placeholder="输入标签，用逗号分隔" 
            v-model="tags" 
            class="form-input"
          />
          <view class="form-hint">例如：风景, AI生成</view>
        </view>
      </template>

      <!-- 文章表单 -->
      <template v-else-if="contentType === 'article'">
        <!-- 标题 -->
        <view class="form-item">
          <view class="form-label">标题</view>
          <input 
            type="text" 
            placeholder="输入文章标题" 
            v-model="title" 
            class="form-input"
          />
        </view>

        <!-- 正文 -->
        <view class="form-item">
          <view class="form-label">正文</view>
          <textarea 
            placeholder="输入文章内容（支持分段）" 
            v-model="content" 
            class="form-textarea"
          ></textarea>
        </view>

        <!-- 插入图片 -->
        <view class="form-item">
          <view class="form-label">插入图片（选填）</view>
          <view 
            class="upload-area" 
            @click="triggerFileInput('articleImage')"
          >
            <uni-icons type="upload" size="32" color="#999"></uni-icons>
            <view class="upload-text">点击插入图片</view>
            <input 
              type="file" 
              accept="image/*" 
              class="file-input" 
              id="articleImageInput"
              @change="handleFileChange"
            />
          </view>
        </view>
      </template>
    </view>

    <!-- 底部操作按钮 -->
    <view class="footer" @click.stop>
      <button class="cancel-btn" @click="handleCancel">取消</button>
      <button class="save-btn" @click="handleSave">保存</button>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      contentType: 'novel',
      title: '',
      content: '',
      tags: '',
      coverFile: '',
      statusBarHeight: 0,
      contentTypes: [
        { label: '小说', value: 'novel' },
        { label: '图片', value: 'image' },
        { label: '文章', value: 'article' }
      ]
    };
  },
  onLoad() {
    // 获取状态栏高度
    this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight;
  },
  methods: {
    triggerFileInput(inputId) {
      document.getElementById(inputId + 'Input').click();
    },
    handleFileChange(e) {
      const files = e.target.files;
      if (files && files.length > 0) {
        const file = files[0];
        const reader = new FileReader();
        reader.onload = (event) => {
          this.coverFile = event.target.result;
        };
        reader.readAsDataURL(file);
      }
    },
    handleSave() {
      // 表单验证
      if (this.contentType === 'novel' || this.contentType === 'article') {
        if (!this.title.trim()) {
          uni.showToast({
            title: '请填写标题',
            icon: 'none',
            duration: 1500
          });
          return;
        }
        if (!this.content.trim()) {
          uni.showToast({
            title: '请填写正文',
            icon: 'none',
            duration: 1500
          });
          return;
        }
      }
      if (this.contentType === 'image' && !this.coverFile) {
        uni.showToast({
          title: '请上传图片',
          icon: 'none',
          duration: 1500
        });
        return;
      }

      // 模拟保存操作
      uni.showToast({
        title: '内容已保存',
        icon: 'success',
        duration: 1500
      });

      // 保存成功后返回首页
      setTimeout(() => {
        uni.navigateTo({
          url: '/pages/home/home'
        });
      }, 1500);
    },
    handleCancel() {
      // 检查是否有未保存的内容
      if (this.title || this.content || this.tags || this.coverFile) {
        uni.showModal({
          title: '提示',
          content: '确定要取消吗？未保存的内容将丢失。',
          success: (res) => {
            if (res.confirm) {
              uni.navigateBack();
            }
          }
        });
      } else {
        uni.navigateBack();
      }
    }
  }
};
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #fff;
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

.content-type-selector {
  display: flex;
  background-color: #fff;
  border-bottom: 1px solid #e5e5e5;
  padding: 0 16px;
}

.type-item {
  flex: 1;
  text-align: center;
  padding: 12px 0;
  font-size: 14px;
  color: #666;
  position: relative;
}

.type-item.active {
  color: #3b82f6;
  font-weight: 500;
}

.type-item.active::after {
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

.form-container {
  padding: 16px;
  background-color: #f5f5f5;
}

.form-item {
  background-color: #fff;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.form-label {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  margin-bottom: 8px;
}

.form-input {
  width: 100%;
  height: 36px;
  border: 1px solid #e5e5e5;
  border-radius: 6px;
  padding: 0 12px;
  font-size: 14px;
  color: #333;
}

.form-input:focus {
  outline: none;
  border-color: #3b82f6;
}

.form-textarea {
  width: 100%;
  min-height: 120px;
  border: 1px solid #e5e5e5;
  border-radius: 6px;
  padding: 12px;
  font-size: 14px;
  color: #333;
  resize: vertical;
}

.form-textarea:focus {
  outline: none;
  border-color: #3b82f6;
}

.upload-area {
  border: 2px dashed #e5e5e5;
  border-radius: 8px;
  padding: 24px;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s;
}

.upload-area:hover {
  border-color: #3b82f6;
  background-color: #f0f9ff;
}

.upload-area.large {
  padding: 40px;
}

.upload-text {
  font-size: 14px;
  color: #666;
  margin-top: 8px;
}

.upload-text.large {
  font-size: 16px;
  margin-top: 12px;
}

.upload-hint {
  font-size: 12px;
  color: #999;
  margin-top: 4px;
}

.file-input {
  display: none;
}

.preview-image-container {
  margin-top: 12px;
  border-radius: 6px;
  overflow: hidden;
}

.preview-image-container.large {
  margin-top: 16px;
}

.preview-image {
  width: 128px;
  height: 180px;
  object-fit: cover;
}

.preview-image.large {
  width: 100%;
  height: 200px;
}

.form-hint {
  font-size: 12px;
  color: #999;
  margin-top: 8px;
}

.footer {
  position: sticky;
  bottom: 0;
  background-color: #fff;
  border-top: 1px solid #e5e5e5;
  padding: 12px 16px;
  display: flex;
  gap: 12px;
}

.cancel-btn, .save-btn {
  flex: 1;
  height: 40px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
}

.cancel-btn {
  background-color: #fff;
  color: #666;
  border: 1px solid #e5e5e5;
}

.save-btn {
  background-color: #3b82f6;
  color: #fff;
  border: none;
}
</style>