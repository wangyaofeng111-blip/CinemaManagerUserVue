<template>
  <div class="register-container">
    <div style="width: 100%; text-align: center;margin: 20px 0 20px 0">
      
            <div style="font-size: 28px;"> 
              <i class="iconfont icon-r-add" style="font-size: 32px;"> </i> 
              <b> Register a new user</b>
            </div>
    </div>
    <div class="register-body">
      
      <el-form class="register-form" ref="registerFormRef" :model="registerForm" :rules="registerFormRules" label-width="80px">
        <el-form-item label="Username" prop="userName">
          <el-input v-model="registerForm.userName" placeholder="enter one user name" clearable></el-input>
        </el-form-item>
        <el-form-item label="user password" prop="password">
          <el-input v-model="registerForm.password" type="password" placeholder="Please enter the password" show-password></el-input>
        </el-form-item>
        <el-form-item label="Confirm Password" prop="confirmPassword">
          <el-input v-model="registerForm.confirmPassword" type="password" placeholder="Please enter the confirmation password" show-password></el-input>
        </el-form-item>
        <el-form-item label="mobile phone number" prop="phoneNumber">
          <el-input v-model="registerForm.phoneNumber" type="text" aria-placeholder="Please enter your phone number" clearable></el-input>
        </el-form-item>
        <el-form-item label="gender">
          <el-radio v-model="gender" label="1">男</el-radio>
          <el-radio v-model="gender" label="0">女</el-radio>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="register" style="font-size: 18px;">
            <i class="iconfont icon-r-yes" style="font-size: 24px;"></i>
             Agree to the following agreement and register</el-button>
        </el-form-item>
        <el-form-item id="protocal">
          <el-link type="primary" style="line-height: 14px;">Cinema Registration Agreement</el-link>
        </el-form-item>
      </el-form>
    </div>
    <div class="footer-mini"></div>
  </div>
</template>

<script>
export default {
  name: "Register",
  data() {
    let validatePass = (rule, value, callback) => {
      if (value === '') {
        callback(new Error('Please enter your password again'))
        // password 是表单上绑定的字段
      } else if (value !== this.registerForm.password) {
        callback(new Error('The password entered twice is inconsistent!'))
      } else {
        callback()
      }
    }
    let checkMobile = (rule, value, cb) => {
      const regMobile = /^(0|86|17951)?(13[0-9]|15[0123456789]|17[678]|18[0-9]|14[57])[0-9]{8}$/
      if (regMobile.test(value)){
        return cb()
      }
      cb(new Error('Please enter a valid mobile phone number'))
    }
    return {
      gender: '1',
      registerForm: {
        userName: '',
        password: '',
        confirmPassword: '',
        phoneNumber: '',
        sex: ''
      },
      registerFormRules: {
        userName: [
          { required: true, message: "Please enter the user name", trigger: "blur"},
          { min: 2, max: 20, message: "The length of the user name is between 2 and 20 characters", trigger: "blur"}
        ],
        password: [
          { required: true, message: "Please enter the password", trigger: "blur"},
          { min:6, max: 16, message: "Length between 6 and 16 characters", trigger: "blur"}
        ],
        confirmPassword: [
          { required: true, validator: validatePass, message: "The two password inputs are inconsistent", trigger: "blur"},
        ],
        phoneNumber: [
          { required: true, message: 'Please enter your phone number', trigger: 'blur' },
          { validator: checkMobile, trigger: 'blur'}
        ]
      }
    }
  },
  methods: {
    register() {
      this.$refs.registerFormRef.validate(async valid => {
        if(!valid) return
        this.registerForm.sex = this.gender === '1'
        axios.defaults.headers.post['Content-Type'] = 'application/json'
        const { data: res} = await axios.post('sysUser/register', JSON.stringify(this.registerForm));
        if(res.code !== 200) return this.$message.error(res.msg);

        this.$message.success("Registration completed!");
        this.$router.push('/login')
        this.$refs.registerFormRef.resetFields()
      })
    },
    toWelcome() {
      this.$router.push('/welcome')
    }
  }
}
</script>

<style scoped>
.register-container{
  width: 100%;
  height: 100%;
}

.header{
  height: 60px;
  border-bottom: deepskyblue solid 2px;
  padding-top: 6px;
  padding-left: 500px;
  padding-bottom: 0;
  cursor: pointer;
}

.register-body{
  /* text-align: center; */
  padding: 0 400px 0 400px;
}

.register-form{
  /* width: 40%;
  margin-left: 25%;
  margin-right: 5%; */
}

.footer-mini{
  border-top: 1px solid #EEE;
  padding-top: 20px;
  text-align: center;
}

.footer{
  margin-top: 20px;
  display: flex;
  justify-content: center;
}
</style>
