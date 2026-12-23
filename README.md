
> **Notice / 迁移提示**: This integration has been merged into [**vaughan-zeng/xiaomi_protocol**](https://github.com/vaughan-zeng/xiaomi_protocol) (HACS-ready, actively maintained). This legacy repository is archived for historical reference.

# Xiaomi Rice Cooker

This is a custom component for home assistant to integrate the Xiaomi Rice Cooker.

Please follow the instructions on [Retrieving the Access Token](https://home-assistant.io/components/xiaomi/#retrieving-the-access-token) to get the API token to use in the configuration.yaml file.

Credits: Thanks to [Rytilahti](https://github.com/rytilahti/python-miio) for all the work.

## Supported devices



| Name                     | Model                 | Model no.            |
| ------------------------ | --------------------- | -------------------- |
|                          | chunmi.cooker.normal1 | IHFB01CM             |
| Mi IH Rice Cooker        | chunmi.cooker.normal2 | IHFB01CM, 2016DP1293 |
|                          | chunmi.cooker.normal3 |                      |
|                          | chunmi.cooker.normal4 |                      |
|                          | chunmi.cooker.normal5 |                      |
| Mi Smart Pressure Cooker | chunmi.cooker.press1  | YLIH01CM             |
|                          | chunmi.cooker.press2  |                      |
|                          | chunmi.cooker.k1pro1  |                      |

## Tested for [chunmi.cooker.k1pro1](https://www.mi.com/buy/detail?product_id=9530&cfrom=search)

V0.1.0

<img width="750" alt="Screen Shot 2021-08-11 at 12 37 05 PM" src="https://user-images.githubusercontent.com/28720993/129057826-2ab4314b-2aa2-41b6-a00c-bde0796c236a.png">

V0.1.1 合并成一台电饭煲两个传感器实体，一个Cooking mode 显示相关设置值；一个Status 显示当前状态。

<img width="497" alt="Screen Shot 2021-08-11 at 8 57 51 PM" src="https://user-images.githubusercontent.com/28720993/129057951-113d6e71-34bf-44a0-95e1-b2297455c270.png">

<img width="404" alt="Screen Shot 2021-08-11 at 8 58 02 PM" src="https://user-images.githubusercontent.com/28720993/129057682-3c83988c-7dfe-4749-b7a9-3b98276e9db8.png">

<img width="401" alt="Screen Shot 2021-08-11 at 8 58 11 PM" src="https://user-images.githubusercontent.com/28720993/129057715-c3459876-34db-4240-a0e7-3ef80abb972b.png">




## Coming soon ... 
