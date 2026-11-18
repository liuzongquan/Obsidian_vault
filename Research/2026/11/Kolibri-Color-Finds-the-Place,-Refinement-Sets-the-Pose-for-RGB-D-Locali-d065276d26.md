---
title: "Kolibri: Color Finds the Place, Refinement Sets the Pose for RGB-D Localization in Colored Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22829"
tags: ["Kolibri", "RGB-D定位", "点云配准"]
---

# Kolibri: Color Finds the Place, Refinement Sets the Pose for RGB-D Localization in Colored Point Clouds

用仅5.6万参数的图网络按颜色与局部形状找位置、再用几何精化定位，单帧82毫秒完成大规模点云中的相机定位。

[阅读原文](https://arxiv.org/abs/2611.22829)

## 内容

arXiv:2611.22829v1 Announce Type: new
Abstract: An agent or robot in a scanned building must locate its camera in rooms that no model saw during training. Point cloud registration methods can align each RGB-D frame with the building's colored point cloud, accurately but at a high cost. We observe that geometric refinement brings nearby initial poses to the same final pose, so the learned component only needs to find the place. Kolibri does this with a graph network of 55,712 parameters that describes 10 cm cubes of points, called cells, by their color, local shape and neighbors. With the same refinement, it matches GeDi on 96 unseen ScanNet rooms (81.4% against 80.3% within 5 cm and 5{\deg}) and on a held-out test of 10 further rooms, in 82 ms per frame on an RTX 2080 Ti. The saved time allows for search without a room label. In one point cloud of 100 rooms, Kolibri loses 1.3 points against knowing the room, while retrieving the room first loses 56.0. In a hospital emergency department scene from a real scan, it localizes 86.5% of the frames rendered from the scan in 384 ms each, where GeDi needs 91 minutes per frame on cubes of the scan for a similar recall. The method needs colors that agree between the frame and the point cloud. On gray frames and across cameras with different color responses, point cloud registration methods keep the lead.
