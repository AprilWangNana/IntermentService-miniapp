<template>
	<view class="page">
		<view class="hero">
			<image class="hero-image" :src="heroImage" mode="aspectFill"></image>
			<view class="hero-mask"></view>
			<view class="hero-copy">
				<text class="hero-eyebrow">专业服务 · 值得信赖</text>
				<text class="hero-title">一站式殡葬用品服务</text>
				<text class="hero-subtitle">24小时配送 · 品质保证</text>
			</view>
		</view>

		<view class="section">
			<text class="section-title">商品分类</text>
			<view class="category-grid">
				<view
					v-for="category in categories"
					:key="category.name"
					class="category-card"
					hover-class="category-card--active"
				>
					<text class="category-icon">{{ category.icon }}</text>
					<text class="category-name">{{ category.name }}</text>
				</view>
			</view>
		</view>

		<view class="section product-section">
			<view class="section-head">
				<text class="section-title">相关产品</text>
				<view class="more-link" hover-class="more-link--active">
					<text>查看更多</text>
					<text class="more-arrow">›</text>
				</view>
			</view>

			<view class="product-grid">
				<view
					v-for="product in products"
					:key="product.name"
					class="product-card"
					hover-class="product-card--active"
				>
					<image class="product-image" :src="product.image" mode="aspectFill"></image>
					<view class="product-info">
						<text class="product-name">{{ product.name }}</text>
						<text class="product-price">¥{{ product.price }}</text>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				heroImage: 'https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1200&q=80',
				categories: [
					{ name: '花圈花篮', icon: '🌺' },
					{ name: '骨灰盒', icon: '🏺' },
					{ name: '祭祀用品', icon: '🕯️' },
					{ name: '寿衣寿被', icon: '👔' },
					{ name: '蜡烛香烛', icon: '🕯️' },
					{ name: '其他配件', icon: '📿' }
				],
				products: [
					{
						name: '高档花圈',
						price: 680,
						image: 'https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format&fit=crop&w=800&q=80'
					},
					{
						name: '豪华花篮',
						price: 880,
						image: 'https://images.unsplash.com/photo-1525310072745-f49212b5ac6d?auto=format&fit=crop&w=800&q=80'
					},
					{
						name: '白菊花束',
						price: 280,
						image: 'https://images.unsplash.com/photo-1561181286-d3fee7d55364?auto=format&fit=crop&w=800&q=80'
					},
					{
						name: '檀木骨灰盒',
						price: 1680,
						image: 'https://images.unsplash.com/photo-1610701596007-11502861dcfa?auto=format&fit=crop&w=800&q=80'
					},
					{
						name: '素雅香烛套装',
						price: 198,
						image: 'https://images.unsplash.com/photo-1602874801006-70f07dd1e2bd?auto=format&fit=crop&w=800&q=80'
					},
					{
						name: '纪念花束',
						price: 360,
						image: 'https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format&fit=crop&w=800&q=80'
					}
				],
			}
		}
	}
</script>

<style>
	page {
		background: #f5f1ec;
		color: #14213d;
		font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", Helvetica, Arial, sans-serif;
	}

	.page {
		min-height: 100vh;
		background: #f5f1ec;
	}

	.hero {
		position: relative;
		height: 356rpx;
		overflow: hidden;
	}

	.hero-image,
	.hero-mask {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
	}

	.hero-mask {
		background: linear-gradient(90deg, rgba(113, 72, 26, 0.74), rgba(63, 57, 33, 0.34));
	}

	.hero-copy {
		position: absolute;
		left: 38rpx;
		bottom: 38rpx;
		display: flex;
		flex-direction: column;
		color: #ffffff;
	}

	.hero-eyebrow {
		margin-bottom: 18rpx;
		font-size: 24rpx;
		font-weight: 600;
		line-height: 1.2;
	}

	.hero-title {
		font-size: 34rpx;
		font-weight: 500;
		line-height: 1.25;
	}

	.hero-subtitle {
		margin-top: 18rpx;
		font-size: 24rpx;
		line-height: 1.2;
	}

	.section {
		padding: 28rpx 24rpx 0;
	}

	.section-title {
		display: block;
		font-size: 30rpx;
		font-weight: 600;
		line-height: 1.3;
		color: #050b18;
	}

	.category-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 18rpx;
		margin-top: 22rpx;
	}

	.category-card {
		height: 144rpx;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		border-radius: 12rpx;
		background: #ffffff;
		box-shadow: 0 4rpx 12rpx rgba(44, 37, 31, 0.14);
		transition: transform 0.16s ease, box-shadow 0.16s ease;
	}

	.category-card--active {
		transform: scale(0.98);
		box-shadow: 0 2rpx 8rpx rgba(44, 37, 31, 0.12);
	}

	.category-icon {
		height: 48rpx;
		font-size: 42rpx;
		line-height: 48rpx;
	}

	.category-name {
		margin-top: 18rpx;
		font-size: 24rpx;
		line-height: 1.1;
		color: #14213d;
	}

	.product-section {
		padding-top: 38rpx;
	}

	.section-head {
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.more-link {
		display: flex;
		align-items: center;
		min-height: 44rpx;
		font-size: 20rpx;
		line-height: 1;
		color: #25304a;
	}

	.more-link--active {
		opacity: 0.68;
	}

	.more-arrow {
		margin-left: 8rpx;
		font-size: 38rpx;
		line-height: 32rpx;
		color: #4e596f;
	}

	.product-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 18rpx;
		margin-top: 22rpx;
	}

	.product-card {
		overflow: hidden;
		border-radius: 12rpx;
		background: #ffffff;
		box-shadow: 0 4rpx 12rpx rgba(44, 37, 31, 0.12);
		transition: transform 0.16s ease, box-shadow 0.16s ease;
	}

	.product-card--active {
		transform: translateY(2rpx);
		box-shadow: 0 2rpx 8rpx rgba(44, 37, 31, 0.1);
	}

	.product-image {
		display: block;
		width: 100%;
		height: 292rpx;
		background: #ded6cc;
	}

	.product-info {
		padding: 20rpx 20rpx 22rpx;
	}

	.product-name {
		display: block;
		font-size: 24rpx;
		line-height: 1.2;
		color: #14213d;
	}

	.product-price {
		display: block;
		margin-top: 14rpx;
		font-size: 26rpx;
		font-weight: 500;
		line-height: 1;
		color: #663607;
	}

	.tabbar-placeholder {
		height: 132rpx;
	}

	.tabbar {
		position: fixed;
		left: 0;
		right: 0;
		bottom: 0;
		z-index: 999;
		display: flex;
		height: 112rpx;
		border-top: 1rpx solid #e4ded7;
		background: #ffffff;
		box-sizing: border-box;
	}

	.tabbar-item {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		color: #6e7480;
		height: 112rpx;
	}

	.tabbar-item--active {
		color: #6b3f1b;
	}

	.tabbar-icon {
		height: 42rpx;
		font-size: 38rpx;
		line-height: 42rpx;
	}

	.tabbar-text {
		margin-top: 4rpx;
		font-size: 18rpx;
		line-height: 1.2;
	}
</style>
