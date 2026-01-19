<!--
 * @Description: 
 * @Author: Rabbiter
 * @Date: 2023-02-24 18:08:34
-->
<template>
    <div>
        <el-menu
            :default-active="$route.path"
            class="el-menu-demo"
            mode="horizontal"
            background-color="#545c64"
            text-color="#fff"
            active-text-color="#ffd04b"
            router
        >
            <el-menu-item
                v-for="item in menuList"
                :key="item.id"
                :index="item.path"
            >
                <i :class="item.icon" style="font-size: 36px"> </i>
                <b style="font-size: 22px"> {{ item.name }}</b>
            </el-menu-item>
        </el-menu>
        <router-view></router-view>
    </div>
</template>

<script>
export default {
    data() {
        return {
            menuList: [
                {
                    id: 1,
                    name: "Overall box office chart",
                    path: "/rankingList/totalBoxOfficeList",
                    icon: "iconfont icon-r-paper",
                },
                {
                    id: 2,
                    name: "Domestic box office chart",
                    path: "/rankingList/domesticBoxOfficeList",
                    icon: "iconfont icon-r-user2",
                },
                {
                    id: 3,
                    name: "Foreign box office chart",
                    path: "/rankingList/foreignBoxOfficeList",
                    icon: "iconfont icon-r-shield",
                },
            ],
        };
    },
    methods: {},
};
</script>

<style scoped>
.el-menu {
    display: flex;
    justify-content: space-between;
}

.el-menu-item {
    font-size: 16px;
}
</style>
