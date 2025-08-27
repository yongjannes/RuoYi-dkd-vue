<template>
  <div class="app-container">
    <el-form :model="queryParams" ref="queryRef" :inline="true">
      <el-form-item label="商品类型搜索" prop="className" label-width="100px">
        <el-input v-model="queryParams.className" placeholder="请输入" clearable @keyup.enter="handleQuery" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
        <el-button @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <el-row class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" @click="handleAdd">新增</el-button>
      </el-col>
    </el-row>

    <el-table :data="skuClassList" v-loading="loading">
      <el-table-column label="序号" type="index" width="55" align="center" />
      <el-table-column label="商品类型" align="center" prop="className" />
      <el-table-column label="创建日期" align="center">
        <template #default>
          <span>2025-08-27 08:50:08</span>
        </template>
      </el-table-column>
      <el-table-column label="操作" align="center" class-name="small-padding fixed-width">
        <template #default="scope">
          <el-button link type="primary" @click="handleUpdate(scope.row)">修改</el-button>
          <el-button link type="primary" @click="handleDelete(scope.row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <el-dialog :title="title" v-model="open" width="500px" append-to-body>
      <el-form ref="skuClassRef" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="商品类型" prop="className">
          <el-input v-model="form.className" placeholder="请输入商品类型" />
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button type="primary" @click="submitForm">确 定</el-button>
          <el-button @click="cancel">取 消</el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup name="SkuClass">
import { listSkuClass, getSkuClass, delSkuClass, addSkuClass, updateSkuClass } from "@/api/manage/skuClass";

const { proxy } = getCurrentInstance();

const skuClassList = ref([]);
const open = ref(false);
const loading = ref(true);
const title = ref("");

const data = reactive({
  form: {},
  queryParams: {
    className: null,
  },
  rules: {
    className: [
      { required: true, message: "商品类型不能为空", trigger: "blur" }
    ],
  }
});

const { queryParams, form, rules } = toRefs(data);

/** 查询商品类型列表 */
function getList() {
  loading.value = true;
  listSkuClass(queryParams.value).then(response => {
    skuClassList.value = response.rows || response;
    loading.value = false;
  });
}

// 取消按钮
function cancel() {
  open.value = false;
  reset();
}

// 表单重置
function reset() {
  form.value = {
    className: null,
  };
  proxy.resetForm("skuClassRef");
}

/** 搜索按钮操作 */
function handleQuery() {
  getList();
}

/** 重置按钮操作 */
function resetQuery() {
  proxy.resetForm("queryRef");
  handleQuery();
}

/** 新增按钮操作 */
function handleAdd() {
  reset();
  open.value = true;
  title.value = "添加商品类型";
}

/** 修改按钮操作 */
function handleUpdate(row) {
  reset();
  getSkuClass(row.classId).then(response => {
    form.value = response.data;
    open.value = true;
    title.value = "修改商品类型";
  });
}

/** 提交按钮 */
function submitForm() {
  proxy.$refs["skuClassRef"].validate(valid => {
    if (valid) {
      if (form.value.classId != null) {
        updateSkuClass(form.value).then(response => {
          proxy.$modal.msgSuccess("修改成功");
          open.value = false;
          getList();
        });
      } else {
        addSkuClass(form.value).then(response => {
          proxy.$modal.msgSuccess("新增成功");
          open.value = false;
          getList();
        });
      }
    }
  });
}

/** 删除按钮操作 */
function handleDelete(row) {
  proxy.$modal.confirm('是否确认删除商品类型为"' + row.className + '"的数据项？').then(function () {
    return delSkuClass(row.classId);
  }).then(() => {
    getList();
    proxy.$modal.msgSuccess("删除成功");
  }).catch(() => { });
}

getList();
</script>