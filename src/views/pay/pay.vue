<template>
  <div>
    <button @click="initiatePayment">发起支付宝支付</button>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  methods: {
    async initiatePayment() {
      const params = {
        traceNo: '123456',       // 你的订单号
        totalAmount: 0.01,       // 金额
        subject: '测试支付'       // 标题
      };

      try {
        // 调用后端 /pay 接口（替换为你的后端基URL）
        //const baseUrl = 'http://localhost:8080';  // 开发环境；生产环境改为线上域名
        const response = await axios.get(`${baseUrl}/pay`, { params });

        // 响应是 HTML 表单字符串，直接渲染到新窗口或 iframe
        const newWindow = window.open();  // 打开新窗口
        newWindow.document.write(response.data);  // 写入表单
        newWindow.document.forms[0].submit();     // 自动提交表单，跳转支付宝

        // 或者用 div 内渲染（但推荐新窗口避免干扰）
        // this.$refs.paymentForm.innerHTML = response.data;
        // this.$refs.paymentForm.querySelector('form').submit();
      } catch (error) {
        console.error('支付发起失败:', error);
        alert('支付失败，请重试');
      }
    }
  }
};
</script>
