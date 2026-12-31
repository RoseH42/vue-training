<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const version = "v2";
const apiPath = "roseforever";
const baseUrl = "https://ec-course-api.hexschool.io";

const isLoading = ref(true);

const products = ref([]);
const errorMessage = ref("");

const getProducts = async () => {
    isLoading.value = true;
    errorMessage.value = "";

    try {
        const response = await axios.get(`${baseUrl}/${version}/api/${apiPath}/admin/products`);
        products.value = Object.values(response.data.products);

    } catch (error) {
        errorMessage.value = "取得產品資料失敗，請稍後再試。";
        console.error("error", error.response?.data ?? error.message);

    } finally {
        isLoading.value = false;
    }
};

const selectedProduct = ref(null);

const showProductDetails = (product) => {
    selectedProduct.value = product;
};

onMounted(() => {
    getProducts();
});
</script>

<template>
    <div class="container">
        <div v-if="isLoading" class="d-flex justify-content-center align-items-center" style="height: 100vh;">
            <div class="spinner-border text-primary" role="status">
                <span class="visually-hidden">Loading...</span>
            </div>
        </div>

        <div v-else-if="errorMessage" class="alert alert-danger mt-3" role="alert">
            {{ errorMessage }}
        </div>

        <div v-else class="row py-3">
            <div class="col-md-6">
                <h2>產品列表</h2>
                <table class="table mt-4">
                    <thead>
                        <tr>
                            <th width="150">產品名稱</th>
                            <th width="120">原價</th>
                            <th width="120">售價</th>
                            <th width="120">是否啟用</th>
                            <th width="150">查看細節</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="product in products" :key="product.id">
                            <td width="150">{{ product.title }}</td>
                            <td width="120">${{ product.origin_price }}</td>
                            <td width="120">${{ product.price }}</td>
                            <td width="120">{{ product.is_enabled ? '啟用' : '未啟用' }}</td>
                            <td width="150">
                                <button class="btn btn-primary" @click="showProductDetails(product)">查看細節</button>
                            </td>
                        </tr>
                    </tbody>
                </table>
                <p>目前有 <span>{{ products.length }}</span> 項產品</p>
            </div>
            <div class="col-md-6">
                <h2>產品細節</h2>
                <div class ="card">
                    <div class="card-body" v-if="selectedProduct">

                        <div id="carouselExampleFade" class="carousel slide carousel-fade" data-bs-ride="false" :key="selectedProduct.id">
                            <div class="carousel-inner">
                                <!-- 主圖 -->
                                <div class="carousel-item active">
                                    <img :src="selectedProduct.imageUrl" class="d-block w-100" :alt="selectedProduct.title">
                                </div>

                                <!-- 輪播圖片 -->
                                <div class="carousel-item" v-for="(image, index) in selectedProduct.imagesUrl" :key="index">
                                    <img :src="image" class="d-block w-100" :alt="selectedProduct.title">
                                </div>
                            </div>

                            <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleFade" data-bs-slide="prev">
                                <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                                <span class="visually-hidden">Previous</span>
                            </button>
                            <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleFade" data-bs-slide="next">
                                <span class="carousel-control-next-icon" aria-hidden="true"></span>
                                <span class="visually-hidden">Next</span>
                            </button>
                        </div>

                        <h5 class="card-title mt-3">
                            {{ selectedProduct.title }}
                            <span class="badge bg-primary mb-2">{{ selectedProduct.category }}</span>
                        </h5>
                        <p class="card-text">原價：${{ selectedProduct.origin_price }}</p>
                        <p class="card-text">售價：${{ selectedProduct.price }}</p>
                        <p class="card-text">內容：{{ selectedProduct.content }}</p>
                        <p class="card-text">描述：{{ selectedProduct.description }}</p>
                    </div>
                    <div class="card-body" v-else>
                        <p class="card-text text-secondary">請選擇一個產品以查看細節</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>

.carousel-item img {
    max-height: 300px;
    object-fit: contain;
}

</style>