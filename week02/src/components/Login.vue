<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const version = "v2";
const apiPath = "roseforever";
const baseUrl = "https://ec-course-api.hexschool.io";

const user = ref({ username: "", password: "" });

const isChecking = ref(true);
const isLoggingIn = ref(false);
const emit = defineEmits(['login-success']);


// 檢查 Token 是否存在，若存在則設定 axios 的 Authorization header
const savedToken = document.cookie
    .split("; ")
    .find(item => item.startsWith('hexToken='))
    ?.slice('hexToken='.length) || null;

if (savedToken) {
    axios.defaults.headers.common["Authorization"] = savedToken;
}

// 登入函式
const login = async () => {
    isLoggingIn.value = true;

    try {
        const response = await axios.post(`${baseUrl}/${version}/admin/signin`, user.value);

        if (response.data.success) {
            const { token, expired } = response.data;
            document.cookie = `hexToken=${token}; expires=${new Date(expired).toUTCString()}; path=/`;
            axios.defaults.headers.common['Authorization'] = token;
            alert("登入成功");

            emit('login-success');
            user.value = { username: "", password: ""}
        }

    } catch (error) {
        alert("登入失敗，請檢查帳號密碼");
        console.error("error", error.response?.data ?? error.message);

    }

    finally {
        isLoggingIn.value = false;
    }
};

// 檢查登入狀態
const checkLogin = async () => {
    try {
        const response = await axios.post(`${baseUrl}/${version}/api/user/check`);

        if (response.data.success) {
            console.log("登入成功");
            emit('login-success');
        } else {
            console.log("登入失敗");

            delete axios.defaults.headers.common["Authorization"];
            document.cookie = "hexToken=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/";
        }

    } catch (error) {
        console.error("尚未登入或登入已過期");

        delete axios.defaults.headers.common["Authorization"];
        document.cookie = "hexToken=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/";

    } finally {
        isChecking.value = false;
    }
};

onMounted(() => {
    if (savedToken) {
        checkLogin()
    } else {
        isChecking.value = false;
    }
});
</script>

<template>
    <div class="container d-flex justify-content-center align-items-center">
        <div v-if="isChecking">
            <div class="d-flex justify-content-center align-items-center" style="height: 100vh;">
                <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">Loading...</span>
                </div>
            </div>
        </div>

        <div v-else class="login-card">
            <h1 class="text-center mb-4">會員登入</h1>
            <form @submit.prevent="login">
                <div class="form-group">
                    <label for="username">帳號</label>
                    <input id="username" class="form-control" type="email" v-model="user.username" autocomplete="username" placeholder="請輸入帳號" required />
                </div>
                <div class="form-group">
                    <label for="password">密碼</label>
                    <input id="password" class="form-control" type="password" v-model="user.password" autocomplete="current-password" placeholder="請輸入密碼" required />
                </div>
                <button type="submit" class="btn btn-primary w-100" :disabled="isLoggingIn">登入</button>
            </form>
        </div>        
    </div>
</template>

<style scoped>
    .container {
        height: 100vh;
        max-width: 100%;
    }

    .login-card {
        width: 400px;
        padding: 20px;
        border: 1px solid #ccc;
        border-radius: 5px;
        box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    }

    .form-group {
        margin-bottom: 15px;
    }

    label {
        display: block;
        margin-bottom: 5px;
    }

    input {
        width: 100%;
        padding: 8px;
        box-sizing: border-box;
    }

    button {
        padding: 10px;
        border-radius: 5px;
    }
</style>