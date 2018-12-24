Welcome to the vue-admin wiki!
生成FORM表单部分参数注释
/**
 * 表格表头数据
 * @label: 列表TH名称
 * @replaceName: TD跳转的路由name,默认不跳转
 * @width: TD的宽度，默认平均等分
 * @customize: 自定义TD或者按钮
 * @name: 列表TR显示DATA的别名(重要)
 * @size: 按钮大小（medium/small/mini 默认为medium）
 * @operating：列表操作按钮，包含按钮的名字，按钮类型以及按钮操作（例如：编辑/删除）
*/

/**
  * 表格操作数据
  * @type {{formData: {labelWidth: string, labelPosition: string, max: string, formList: {type: string, inputType: string, disabled: boolean, inputLabel: string, modelName: string, placeholder: string, required: boolean, defaultValue: null}[]}, buttonList: *[]}}
  * @labelWidth：输入框前名称的宽度(默认为80px)
  * @labelPosition：输入框位置（默认left）
  * @max 表单宽度（默认block）
  * @formList： 循环input
  * @type：input的类型（输入框/下拉框/文本域/···）
  * @inputType： 输入框类型（text/tel/email），此处为了后面做验证的扩展
  * @disabled：是否禁用
  * @inputLabel：input前面label(名称)
  * @modelName：用于操作后返回数据时候KEY
  * @placeholder：input说明
  * @required: 是否必须填写(前面加*)
  * @defaultValue：默认值
  * @buttonList：按钮
  * @type：按钮类型（button/sunmit）
  * @operating: 按钮操作类型
  * @size: 按钮大小（medium/small/mini 默认为medium）
  * @buttonName：按钮名称
  */