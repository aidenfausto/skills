# 注释示例

## 普通函数

```js
/**
 * 根据筛选条件查询楼盘列表，并同步分页总数。
 * @param {BuildingQueryParams} params 查询参数
 * @returns {Promise<BuildingListResponse>} 楼盘列表响应
 */
async function fetchBuildingList(params) {
  const response = await getBuildingList(params)
  pageState.total = response.total
  return response
}
```

## 关键状态

```js
/** 当前选中的楼盘 ID，用于联动详情区和编辑弹窗。 */
const activeBuildingId = ref("")
```

含义清晰的普通局部变量不需要逐个注释。

## Apifox TypeScript 输入

以下类型表示从 Apifox 复制的原始依据：

```ts
interface FamilyMemberDetailParams {
  memberId: string
}

interface RoomPermission {
  roomId: string
  roomName: string
  enabled: boolean
}

interface FamilyMemberDetail {
  userId: string
  userName: string
  permissionType: 0 | 1 | 2
  avatarUrl?: string | null
  roomPermissions: RoomPermission[]
}

interface FamilyMemberDetailResponse {
  code: number
  message: string
  data: FamilyMemberDetail
}
```

## 转换后的 JavaScript JSDoc

```js
/**
 * @typedef {Object} FamilyMemberDetailParams
 * @property {string} memberId 成员 ID
 */

/**
 * @typedef {Object} RoomPermission
 * @property {string} roomId 房间 ID
 * @property {string} roomName 房间名称
 * @property {boolean} enabled 是否拥有房间权限
 */

/**
 * @typedef {Object} FamilyMemberDetail
 * @property {string} userId 用户 ID
 * @property {string} userName 用户名称
 * @property {0|1|2} permissionType 成员权限类型
 * @property {string|null} [avatarUrl] 头像地址
 * @property {RoomPermission[]} roomPermissions 房间权限列表
 */

/**
 * @typedef {Object} FamilyMemberDetailResponse
 * @property {number} code 响应状态码
 * @property {string} message 响应消息
 * @property {FamilyMemberDetail} data 成员详情
 */

/**
 * 查询家庭成员详情。
 * Method: GET
 * Path: /api/family/member/detail
 * 接口 ID: family:member:detail
 * 接口地址: https://example.com/api/family/member/detail
 * @param {FamilyMemberDetailParams} params 查询参数
 * @returns {Promise<FamilyMemberDetailResponse>} 成员详情响应
 */
export function getFamilyMemberDetail(params) {
  return request.get("/api/family/member/detail", { params })
}
```

字段名、类型、可选性和嵌套关系来自 Apifox。实际项目中只能补充有接口文档、真实响应或调用代码依据的字段说明。

## Template 区块

```vue
<template>
  <!-- 左侧筛选与列表区域：负责条件筛选、结果浏览和条目切换。 -->
  <section class="building-list-panel">
    ...
  </section>

  <!-- 右侧详情区域：展示当前选中楼盘的信息和操作入口。 -->
  <section class="building-detail-panel">
    ...
  </section>
</template>
```

## 反例

```js
// 获取数据
const data = await getData()

// 设置值
status.value = true
```

问题：

- 注释只复述表面动作。
- 命名缺乏业务语义。
- 没有提供约束、原因或数据结构信息。
