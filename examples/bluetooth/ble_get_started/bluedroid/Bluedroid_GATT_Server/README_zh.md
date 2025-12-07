| Supported Targets | ESP32 | ESP32-C2 | ESP32-C3 | ESP32-C5 | ESP32-C6 | ESP32-C61 | ESP32-H2 | ESP32-S3 |
| ----------------- | ----- | -------- | -------- | -------- | -------- | --------- | -------- | -------- |

# Bluedroid GATT 服务器示例

## 概述

此示例基于 Bluedroid Connection 示例扩展，进一步介绍：

1. 如何实现 GATT 服务器
2. 如何处理特征（Characteristic）访问请求
    1. 通过写操作示例演示 LED 控制
    2. 通过读和指示（indicate）示例演示心率测量（模拟）

该示例使用 ESP32 的蓝牙控制器和 Bluedroid 主机栈。

要测试此演示，可以使用任意 BLE 扫描器应用。

## 亲自尝试

### 设置目标设备

在项目配置和构建之前，请确保使用以下命令设置正确的芯片目标：

``` shell
idf.py set-target <chip_name>
```

例如，如果你使用的是 ESP32，则输入：

``` shell
idf.py set-target esp32
```

### 构建与烧录

运行以下命令以构建、烧录并监视项目串口输出：

``` shell
idf.py -p <PORT> flash monitor
```

例如，如果对应的串口为 `/dev/ttyACM0`，则：

``` shell
idf.py -p /dev/ttyACM0 flash monitor
```

(要退出串口监视器，请按 Ctrl-]。)

有关使用 ESP-IDF 配置和构建项目的完整步骤，请参阅《入门指南》（Getting Started Guide）：https://idf.espressif.com/

## 代码说明

### 概览

1. 初始化
    1. 初始化 LED、NVS flash、Bluedroid 主机栈、GAP 服务
    2. 初始化 GATT 服务并注册主服务与特征
    3. 启动心率更新任务线程
2. 等待 Bluedroid 主机栈开始广播（advertising）；等待连接事件到来
3. 建立连接后，等待 GATT 特征访问事件到来
    1. 在写入 LED 事件时，根据写入值打开或关闭 LED
    2. 在读取心率事件时，发送当前的心率测量模拟值
    3. 在心率指示（indicate）事件时，启用心率指示

### 入口函数

在此示例中，我们有两个 GATT 服务配置文件（profiles）：心率（Heart Rate）和 LED 控制（Automation IO）。心率配置用于模拟心率测量，LED 控制配置用于控制 ESP32 板载 LED。因此，总共需要为两个 GATT 服务注册两个应用 ID。

示例代码：

``` c
void app_main(void)
{
    ...
    ret = esp_ble_gatts_app_register(HEART_PROFILE_APP_ID);
    if (ret) {
        ESP_LOGE(GATTS_TAG, "app register error, error code = %x", ret);
        return;
    }

    ret = esp_ble_gatts_app_register(AUTO_IO_PROFILE_APP_ID);
    if (ret) {
        ESP_LOGE(GATTS_TAG, "app register error, error code = %x", ret);
        return;
    }
    ...
}
```

随后，在 Bluedroid 主机任务初始化完成后，我们会创建另一个在 `heart_rate_task` 中定义的任务，用于每秒更新心率模拟值并在启用时发送指示。

### GATT 服务

在此示例中，定义了两个 GATT 主服务（primary services）：

- 心率服务（UUID：`0x180D`）
- Automation IO 服务（UUID：`0x1815`）

特征（characteristics）与描述符（descriptors）通过 GATT 事件按顺序添加。

在心率服务成功初始化后，我们将启动一个任务，每秒模拟一次心率测量，并把该值更新到心率测量特征的值中。

示例代码片段展示了如何在注册、创建服务、添加特征与描述符后启动任务：

``` c
static void heart_gatts_profile_event_handler(esp_gatts_cb_event_t event, esp_gatt_if_t gatts_if, esp_ble_gatts_cb_param_t *param)
{
    ...
    case ESP_GATTS_REG_EVT:
        ESP_LOGI(GATTS_TAG, "GATT server register, status %d, app_id %d", param->reg.status, param->reg.app_id);
        gl_profile_tab[HEART_PROFILE_APP_ID].service_id.is_primary = true;
        gl_profile_tab[HEART_PROFILE_APP_ID].service_id.id.inst_id = 0x00;
        gl_profile_tab[HEART_PROFILE_APP_ID].service_id.id.uuid.len = ESP_UUID_LEN_16;
        gl_profile_tab[HEART_PROFILE_APP_ID].service_id.id.uuid.uuid.uuid16 = HEART_RATE_SVC_UUID;

        // 配置广播数据
        esp_err_t ret = esp_ble_gap_config_adv_data(&adv_data);
        if(ret){
            ESP_LOGE(GATTS_TAG, "config adv data failed, error code = %x", ret);
            break;
        }

        esp_ble_gatts_create_service(gatts_if, &gl_profile_tab[HEART_PROFILE_APP_ID].service_id, HEART_NUM_HANDLE);
        break;
    case ESP_GATTS_CREATE_EVT:
        // 服务已创建，现在添加特征声明
        ESP_LOGI(GATTS_TAG, "Service create, status %d, service_handle %d", param->create.status, param->create.service_handle);
        gl_profile_tab[HEART_PROFILE_APP_ID].service_handle = param->create.service_handle;
        gl_profile_tab[HEART_PROFILE_APP_ID].char_uuid.len = ESP_UUID_LEN_16;
        gl_profile_tab[HEART_PROFILE_APP_ID].char_uuid.uuid.uuid16 = HEART_RATE_CHAR_UUID;
        esp_ble_gatts_start_service(gl_profile_tab[HEART_PROFILE_APP_ID].service_handle);
        heart_property = ESP_GATT_CHAR_PROP_BIT_READ | ESP_GATT_CHAR_PROP_BIT_INDICATE;
        ret = esp_ble_gatts_add_char(gl_profile_tab[HEART_PROFILE_APP_ID].service_handle, &gl_profile_tab[HEART_PROFILE_APP_ID].char_uuid,
                            ESP_GATT_PERM_READ,
                            heart_property,
                            &heart_rate_attr, NULL);
        if (ret) {
            ESP_LOGE(GATTS_TAG, "add char failed, error code = %x", ret);
        }
        break;
    case ESP_GATTS_ADD_CHAR_EVT:
        ESP_LOGI(GATTS_TAG, "Characteristic add, status %d, attr_handle %d, char_uuid %x",
                 param->add_char.status, param->add_char.attr_handle, param->add_char.char_uuid.uuid.uuid16);
        gl_profile_tab[HEART_PROFILE_APP_ID].char_handle = param->add_char.attr_handle;
        gl_profile_tab[HEART_PROFILE_APP_ID].descr_uuid.len = ESP_UUID_LEN_16;
        gl_profile_tab[HEART_PROFILE_APP_ID].descr_uuid.uuid.uuid16 = ESP_GATT_UUID_CHAR_CLIENT_CONFIG;
        ESP_LOGI(GATTS_TAG, "heart rate char handle %d", param->add_char.attr_handle);
        ret = esp_ble_gatts_add_char_descr(gl_profile_tab[HEART_PROFILE_APP_ID].service_handle, &gl_profile_tab[HEART_PROFILE_APP_ID].descr_uuid,
                            ESP_GATT_PERM_READ | ESP_GATT_PERM_WRITE, NULL, NULL);
        break;
    case ESP_GATTS_ADD_CHAR_DESCR_EVT:
        ESP_LOGI(GATTS_TAG, "Descriptor add, status %d, attr_handle %u",
                 param->add_char_descr.status, param->add_char_descr.attr_handle);
        gl_profile_tab[HEART_PROFILE_APP_ID].descr_handle = param->add_char_descr.attr_handle;
        xTaskCreate(heart_rate_task, "Heart Rate", 2 * 1024, NULL, 5, NULL);
        break;
    ...
}

static void auto_io_gatts_profile_event_handler(esp_gatts_cb_event_t event, esp_gatt_if_t gatts_if, esp_ble_gatts_cb_param_t *param)
{
    ...
    case ESP_GATTS_REG_EVT:
        ESP_LOGI(GATTS_TAG, "GATT server register, status %d, app_id %d", param->reg.status, param->reg.app_id);
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_id.is_primary = true;
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_id.id.inst_id = 0x00;
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_id.id.uuid.len = ESP_UUID_LEN_16;
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_id.id.uuid.uuid.uuid16 = AUTO_IO_SVC_UUID;
        esp_ble_gatts_create_service(gatts_if, &gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_id, AUTO_IO_NUM_HANDLE);
        break;
    case ESP_GATTS_CREATE_EVT:
        // 服务已创建，现在添加特征声明
        ESP_LOGI(GATTS_TAG, "Service create, status %d, service_handle %d", param->create.status, param->create.service_handle);
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_handle = param->create.service_handle;
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].char_uuid.len = ESP_UUID_LEN_128;
        memcpy(gl_profile_tab[AUTO_IO_PROFILE_APP_ID].char_uuid.uuid.uuid128, led_chr_uuid, ESP_UUID_LEN_128);

        esp_ble_gatts_start_service(gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_handle);
        auto_io_property = ESP_GATT_CHAR_PROP_BIT_WRITE ;
        esp_err_t ret = esp_ble_gatts_add_char(gl_profile_tab[AUTO_IO_PROFILE_APP_ID].service_handle, &gl_profile_tab[AUTO_IO_PROFILE_APP_ID].char_uuid,
                            ESP_GATT_PERM_READ | ESP_GATT_PERM_WRITE ,
                            auto_io_property,
                            &led_status_attr, NULL);
        if (ret) {
            ESP_LOGE(GATTS_TAG, "add char failed, error code = %x", ret);
        }
        break;
    case ESP_GATTS_ADD_CHAR_EVT:
        ESP_LOGI(GATTS_TAG, "Characteristic add, status %d, attr_handle %d, char_uuid %x",
                 param->add_char.status, param->add_char.attr_handle, param->add_char.char_uuid.uuid.uuid16);
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].char_handle = param->add_char.attr_handle;
        break;
    case ESP_GATTS_ADD_CHAR_DESCR_EVT:
        ESP_LOGI(GATTS_TAG, "Descriptor add, status %d", param->add_char_descr.status);
        gl_profile_tab[AUTO_IO_PROFILE_APP_ID].descr_handle = param->add_char_descr.attr_handle;
        break;
    ...
}
```

#### Automation IO 服务

在 Automation IO 服务下，有一个 LED 特征，使用厂商自定义的 128 位 UUID（`led_chr_uuid`），并具有读/写权限。

当有数据写入该特征时，Bluedroid 主机会触发 `ESP_GATTS_WRITE_EVT`。如果写入值为 `1`，LED 会被打开，否则会被关闭。

示例代码：

``` c
static void auto_io_gatts_profile_event_handler(esp_gatts_cb_event_t event, esp_gatt_if_t gatts_if, esp_ble_gatts_cb_param_t *param)
{
    ...
    case ESP_GATTS_WRITE_EVT:
        ESP_LOGI(GATTS_TAG, "Characteristic write, value len %u, value ", param->write.len);
        ESP_LOG_BUFFER_HEX(GATTS_TAG, param->write.value, param->write.len);
        if (param->write.value[0]) {
            ESP_LOGI(GATTS_TAG, "LED ON!");
            led_on();
        } else {
            ESP_LOGI(GATTS_TAG, "LED OFF!");
            led_off();
        }
        example_write_event_env(gatts_if, param);
        break;
    ...
}

void example_write_event_env(esp_gatt_if_t gatts_if, esp_ble_gatts_cb_param_t *param)
{
    esp_gatt_status_t status = ESP_GATT_OK;
    if (param->write.need_rsp) {
        esp_ble_gatts_send_response(gatts_if, param->write.conn_id, param->write.trans_id, status, NULL);
    }
}

```


#### 心率服务

在心率服务下，有一个心率测量特征（UUID：`0x2A37`），具有读/指示（read/indicate）权限。该特征下还有一个特征客户端配置描述符（Characteristic Client Config Descriptor），UUID 为 `0x2902`，具有读/写权限。该描述符用于控制该特征是否应当发送通知或指示（notify/indicate）。

所有对心率服务的读写请求都会由 `heart_gatts_profile_event_handler` 处理。
1. 当发生 `ESP_GATTS_READ_EVT` 时，我们将把最新的心率模拟值通过响应发送给指定连接 ID 的客户端。
2. 当发生 `ESP_GATTS_WRITE_EVT` 时，首先判断写入目标是否为特征客户端配置描述符（descr）。如果是，则更新心率特征的通知/指示标志。
3. 如果启用了指示（indicate）标志，当特征值有更新时，我们会向指定连接 ID 的客户端发送包含心率测量数据的指示。

示例代码：

``` c

static void heart_gatts_profile_event_handler(esp_gatts_cb_event_t event, esp_gatt_if_t gatts_if, esp_ble_gatts_cb_param_t *param)
{
    ...
    case ESP_GATTS_READ_EVT:
        ESP_LOGI(GATTS_TAG, "Characteristic read");
        esp_gatt_rsp_t rsp;
        memset(&rsp, 0, sizeof(esp_gatt_rsp_t));
        rsp.attr_value.handle = param->read.handle;
        rsp.attr_value.len = 2;
        memcpy(rsp.attr_value.value, heart_rate_val, sizeof(heart_rate_val));
        esp_ble_gatts_send_response(gatts_if, param->read.conn_id, param->read.trans_id, ESP_GATT_OK, &rsp);
        break;
    case ESP_GATTS_WRITE_EVT:
        ESP_LOGI(GATTS_TAG, "Characteristic write, value len %u, value ", param->write.len);
        ESP_LOG_BUFFER_HEX(GATTS_TAG, param->write.value, param->write.len);

        if (gl_profile_tab[HEART_PROFILE_APP_ID].descr_handle == param->write.handle && param->write.len == 2){
            uint16_t descr_value = param->write.value[1]<<8 | param->write.value[0];
            if (descr_value == 0x0001){
                if (heart_property & ESP_GATT_CHAR_PROP_BIT_NOTIFY){
                    ESP_LOGI(GATTS_TAG, "Notification enable");
                    uint8_t notify_data[15];
                    for (int i = 0; i < sizeof(notify_data); ++i)
                    {
                        notify_data[i] = i%0xff;
                    }
                    // notify_data[] 的大小需小于 MTU 大小
                    esp_ble_gatts_send_indicate(gatts_if, param->write.conn_id, gl_profile_tab[HEART_PROFILE_APP_ID].char_handle,
                                            sizeof(notify_data), notify_data, false);
                }
            }else if (descr_value == 0x0002){
                if (heart_property & ESP_GATT_CHAR_PROP_BIT_INDICATE){
                    ESP_LOGI(GATTS_TAG, "Indication enable");
                    indicate_enabled = true;
                    uint8_t indicate_data[15];
                    for (int i = 0; i < sizeof(indicate_data); ++i)
                    {
                        indicate_data[i] = i%0xff;
                    }
                    // indicate_data[] 的大小需小于 MTU 大小
                    esp_ble_gatts_send_indicate(gatts_if, param->write.conn_id, gl_profile_tab[HEART_PROFILE_APP_ID].char_handle,
                                            sizeof(indicate_data), indicate_data, true);
                }
            }
            else if (descr_value == 0x0000) {
                indicate_enabled = false;
                ESP_LOGI(GATTS_TAG, "Notification/Indication disable");
            } else {
                ESP_LOGE(GATTS_TAG, "Unknown descriptor value");
                ESP_LOG_BUFFER_HEX(GATTS_TAG, param->write.value, param->write.len);
            }
        }
        example_write_event_env(gatts_if, param);
        break;
    case ESP_GATTS_SET_ATTR_VAL_EVT:
        ESP_LOGI(GATTS_TAG, "Attribute value set, status %d", param->set_attr_val.status);
        if(indicate_enabled){
            uint8_t indicate_data[2] = {0};
            memcpy(indicate_data, heart_rate_val, sizeof(heart_rate_val));
            esp_ble_gatts_send_indicate(gatts_if, gl_profile_tab[HEART_PROFILE_APP_ID].conn_id, gl_profile_tab[HEART_PROFILE_APP_ID].char_handle, sizeof(indicate_data), indicate_data, true);
        }
        break;
    ...
}
```

## 观察

如果一切正常，连接到 ESP32 后你应该能看到 4 个服务：

- Generic Access Service
- Generic Attribute Service
- Heart Rate Service
- Automation IO Service

点击 Automation IO Service，你应该能看到 LED 特征。点击上载（upload）按钮，你应该可以写入 `ON` 或 `OFF` 值。发送给设备后，LED 会根据指令打开或关闭。

点击 Heart Rate Service，你应该能看到 Heart Rate Measurement 特征。点击下载（download）按钮，你应该能看到最新的心率测量模拟值，并且它应与串口输出一致。点击订阅（subscribe）按钮，你应该能看到心率测量模拟值每秒更新一次。

## 故障排查

如有任何技术问题，请在 GitHub 上提交一个 issue：https://github.com/espressif/esp-idf/issues 。我们会尽快回复。
