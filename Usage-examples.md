# Single Object Grasping
## [Robotiq Hand-E](https://robotiq.com/products/hand-e-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiqhe_example.yaml](ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiqhe_example.yaml).  
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiqhe_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiqhe.gif width=480>  

## [Robotiq 2F-85](https://robotiq.com/products/2f85-140-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiq85_example.yaml](ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiq85_example.yaml).  
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiq85_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiq85.gif width=480>  

## [Robotiq 2F-140](https://robotiq.com/products/2f85-140-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiq140_example.yaml](ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiq140_example.yaml).
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiq140_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiq140.gif width=480>  

## Suction gripper
- Please refer to [wros2_tutorials/config/planner_params_suction_example.yaml](ros2_ws/humble/src/wros2_tutorials/config/planner_params_suction_example.yaml).
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_suction_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/suction.gif width=480>  

## [CONVUM balloon hand SGB30](https://convum.co.jp/products/en/other-en/sgb/)
- Please refer to [wros2_tutorials/config/planner_params_sgb30_example.yaml](ros2_ws/humble/src/wros2_tutorials/config/planner_params_sgb30_example.yaml).
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_sgb30_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/sgb30.gif width=480>  