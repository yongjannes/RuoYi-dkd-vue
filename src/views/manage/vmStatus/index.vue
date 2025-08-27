<template>
    <div class="app-container">
        <el-form :model="queryParams" ref="queryRef" :inline="true" v-show="showSearch" label-width="68px">
            <el-form-item label="设备编号" prop="innerCode">
                <el-input v-model="queryParams.innerCode" placeholder="请输入设备编号" clearable @keyup.enter="handleQuery" />
            </el-form-item>
            <el-form-item>
                <el-button type="primary" icon="Search" @click="handleQuery">搜索</el-button>
                <el-button icon="Refresh" @click="resetQuery">重置</el-button>
            </el-form-item>
        </el-form>

        <el-table v-loading="loading" :data="vmList" @selection-change="handleSelectionChange">
            <el-table-column label="序号" type="index" width="55" align="center" />
            <el-table-column label="设备编号" align="center" prop="innerCode" />
            <el-table-column label="设备型号" align="center" prop="vmTypeName" />
            <el-table-column label="详细地址" align="left" prop="addr" show-overflow-tooltip="true" />
            <el-table-column label="运营状态" align="center" prop="vmStatus">
                <template #default="scope">
                    <dict-tag :options="vm_status" :value="scope.row.vmStatus" />
                </template>
            </el-table-column>
            <el-table-column label="设备状态" align="center" prop="runningStatusName">
            </el-table-column>
            <el-table-column label="操作" align="center" class-name="small-padding fixed-width">
                <template #default="scope">
                    <el-button link type="primary" @click="getVmInfo(scope.row)"
                        v-hasPermi="['manage:vm:query']">查看详情</el-button>
                </template>
            </el-table-column>
        </el-table>

        <pagination v-show="total > 0" :total="total" v-model:page="queryParams.pageNum"
            v-model:limit="queryParams.pageSize" @pagination="getList" />

    
        <el-dialog :title="title" v-model="open" width="600px" append-to-body>
            <el-descriptions v-if="Object.keys(form).length > 0" title="设备详情" :column="2" border>
                <el-descriptions-item label="设备编号">{{ form.innerCode }}</el-descriptions-item>
                <el-descriptions-item label="供货时间">{{ form.lastSupplyTime }}</el-descriptions-item>
                <el-descriptions-item label="设备型号">{{ form.vmTypeName }}</el-descriptions-item>
                <el-descriptions-item label="设备容量">{{ form.channelMaxCapacity }}</el-descriptions-item>
                <el-descriptions-item label="设备点位">{{ form.nodeId }}</el-descriptions-item>
                <el-descriptions-item label="合作商">{{ form.partnerId }}</el-descriptions-item>
                <el-descriptions-item label="所属区域">{{ form.regionId }}</el-descriptions-item>
                <el-descriptions-item label="设备地址">{{ form.addr }}</el-descriptions-item>
            </el-descriptions>
        </el-dialog>
    </div>
    
</template>

<script setup name="Vm">
import { listVm, getVm, delVm, addVm, updateVm } from "@/api/manage/vm";
import { listVmType } from "@/api/manage/vmType";
import { listPartner } from "@/api/manage/partner";
import { listNode } from "@/api/manage/node";
import { listRegion } from "@/api/manage/region";
import { ref, reactive, toRefs, getCurrentInstance } from "vue";

const { proxy } = getCurrentInstance();
const { vm_status } = proxy.useDict('vm_status');

const vmList = ref([]);
const open = ref(false);
const loading = ref(true);
const showSearch = ref(true);
const ids = ref([]);
const single = ref(true);
const multiple = ref(true);
const total = ref(0);
const title = ref("");

// 字典数据
const vmTypeList = ref([]);
const partnerList = ref([]);
const nodeList = ref([]);
const regionList = ref([]);

const data = reactive({
    form: {},
    queryParams: {
        pageNum: 1,
        pageSize: 10,
        innerCode: null,
        nodeId: null,
        businessType: null,
        regionId: null,
        partnerId: null,
        vmTypeId: null,
        vmStatus: null,
        runningStatus: null,
        policyId: null,
    },
    rules: {
        nodeId: [
            { required: true, message: "点位Id不能为空", trigger: "blur" }
        ],
        vmTypeId: [
            { required: true, message: "设备型号不能为空", trigger: "blur" }
        ],
    }
});

const { queryParams, form, rules } = toRefs(data);

function getVmTypeList() {
    return listVmType({});
}

function getPartnerList() {
    return listPartner({});
}

function getNodeList() {
    return listNode({});
}

function getRegionList() {
    return listRegion({});
}

/** 查询设备管理列表 */
function getList() {
    loading.value = true;
    Promise.all([
        listVm(queryParams.value),
        getVmTypeList(),
        getPartnerList(),
        getNodeList(),
        getRegionList()
    ]).then(([vmRes, vmTypeRes, partnerRes, nodeRes, regionRes]) => {
        vmTypeList.value = vmTypeRes.rows;
        partnerList.value = partnerRes.rows;
        nodeList.value = nodeRes.rows;
        regionList.value = regionRes.rows;

        // 使用所有加载的数据进行映射
        const vmTypeMap = new Map(vmTypeRes.rows.map(t => [t.id, t.name]));
        const partnerMap = new Map(partnerRes.rows.map(p => [p.id, p.name]));
        const nodeMap = new Map(nodeRes.rows.map(n => [n.id, n.addr]));
        const regionMap = new Map(regionRes.rows.map(r => [r.id, r.name]));

        vmList.value = vmRes.rows.map(item => ({
            ...item,
            vmTypeName: vmTypeMap.get(item.vmTypeId) || '未知型号',
            partnerName: partnerMap.get(item.partnerId) || '未知合作商',
            nodeName: nodeMap.get(item.nodeId) || '未知点位',
            regionName: regionMap.get(item.regionId) || '未知区域',
            runningStatusName: item.runningStatus != null ? JSON.parse(item.runningStatus).status == true ? '正常' : '异常' : '异常',
            addr: item.addr || '无'
        }));
        total.value = vmRes.total;
        loading.value = false;
    }).catch(() => {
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
        id: null,
        innerCode: null,
        channelMaxCapacity: null,
        nodeId: null,
        addr: null,
        lastSupplyTime: null,
        businessType: null,
        regionId: null,
        partnerId: null,
        vmTypeId: null,
        vmStatus: null,
        runningStatus: null,
        longitudes: null,
        latitude: null,
        clientId: null,
        policyId: null,
        createTime: null,
        updateTime: null
    };
    proxy.resetForm("vmRef");
}

/** 搜索按钮操作 */
function handleQuery() {
    queryParams.value.pageNum = 1;
    getList();
}

/** 重置按钮操作 */
function resetQuery() {
    proxy.resetForm("queryRef");
    handleQuery();
}

// 多选框选中数据
function handleSelectionChange(selection) {
    ids.value = selection.map(item => item.id);
    single.value = selection.length != 1;
    multiple.value = !selection.length;
}

/** 查看详情按钮操作 */
function getVmInfo(row) {
    reset();
    const _id = row.id || ids.value;
    Promise.all([
        getVm(_id),
        getVmTypeList(),
        getNodeList(),
        getPartnerList(),
        getRegionList()
    ]).then(([vmRes, vmTypeRes, nodeRes, partnerRes, regionRes]) => {
        const vmTypeMap = new Map(vmTypeRes.rows.map(t => [t.id, t.name]));
        const nodeMap = new Map(nodeRes.rows.map(n => [n.id, n.addr]));
        const partnerMap = new Map(partnerRes.rows.map(p => [p.id, p.name]));
        const regionMap = new Map(regionRes.rows.map(r => [r.id, r.name]));

        form.value = {
            ...vmRes.data,
            vmTypeName: vmTypeMap.get(vmRes.data.vmTypeId) || '未知型号',
            nodeName: nodeMap.get(vmRes.data.nodeId) || '未知点位',
            partnerName: partnerMap.get(vmRes.data.partnerId) || '未知合作商',
            regionName: regionMap.get(vmRes.data.regionId) || '未知区域',
            lastSupplyTime: vmRes.data.lastSupplyTime ? new Date(vmRes.data.lastSupplyTime).toLocaleString('zh-CN', { hour12: false }) : '无',
            addr: vmRes.data.addr || '无'
        };
        open.value = true;
        title.value = "设备详情";
    }).catch(() => {
        proxy.$modal.msgError("获取设备详情失败");
    });
}

/** 提交按钮 */
function submitForm() {
    proxy.$refs["vmRef"].validate(valid => {
        if (valid) {
            if (form.value.id != null) {
                updateVm(form.value).then(response => {
                    proxy.$modal.msgSuccess("修改成功");
                    open.value = false;
                    getList();
                });
            } else {
                addVm(form.value).then(response => {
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
    const _ids = row.id || ids.value;
    proxy.$modal.confirm('是否确认删除设备管理编号为"' + _ids + '"的数据项？').then(function () {
        return delVm(_ids);
    }).then(() => {
        getList();
        proxy.$modal.msgSuccess("删除成功");
    }).catch(() => { });
}

/** 导出按钮操作 */
function handleExport() {
    proxy.download('manage/vm/export', {
        ...queryParams.value
    }, `vm_${new Date().getTime()}.xlsx`)
}

getList();
</script>

<style>
/* 根据需要添加或修改样式 */
</style>