# Grasp Planning for a Single Object
## [Robotiq Hand-E](https://robotiq.com/products/hand-e-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiqhe_single_example.yaml](https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiqhe_single_example.yaml).  
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiqhe_single_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiqhe_single.gif width=480>  

## [Robotiq 2F-85](https://robotiq.com/products/2f85-140-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiq85_single_example.yaml](https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiq85_single_example.yaml).  
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiq85_single_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiq85_single.gif width=480>  

## [Robotiq 2F-140](https://robotiq.com/products/2f85-140-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiq140_single_example.yaml](https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiq140_single_example.yaml).
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiq140_single_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiq140_single.gif width=480>  

# Grasp Planning for an Object on a Table
## [Robotiq Hand-E](https://robotiq.com/products/hand-e-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiqhe_obstcl_example.yaml](https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiqhe_obstcl_example.yaml).  
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiqhe_obstcl_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiqhe_obstcl.gif width=480>  

## [Robotiq 2F-85](https://robotiq.com/products/2f85-140-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiq85_obstcl_example.yaml](https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiq85_obstcl_example.yaml).  
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiq85_obstcl_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiq85_obstcl.gif width=480>  

## [Robotiq 2F-140](https://robotiq.com/products/2f85-140-adaptive-robot-gripper)
- Please refer to [wros2_tutorials/config/planner_params_robotiq140_obstcl_example.yaml](https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/ros2_ws/humble/src/wros2_tutorials/config/planner_params_robotiq140_obstcl_example.yaml).
    ```bash
    byobu
    ```  
    ```bash
    ros2 launch wros2_tutorials plan_grasp_launch.py config:=planner_params_robotiq140_obstcl_example.yaml
    ```  
    ```bash
    ros2 service call /plan_grasp std_srvs/srv/Empty
    ```  
    <img src=https://github.com/Osaka-University-Harada-Laboratory/wros2/blob/main/image/robotiq140_obstcl.gif width=480>  