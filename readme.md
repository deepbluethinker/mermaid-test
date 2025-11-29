```mermaid
flowchart TD
    %% 定义样式
    classDef startend fill:#f9f,stroke:#333,stroke-width:2px;
    classDef process fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef subproc fill:#e0f2f1,stroke:#00695c,stroke-width:2px,stroke-dasharray: 5 5;

    Start((开始)) --> Init[初始化参数:\n1. 沉降曲线数据 C\n2. 线段标准长 L (中部槽长度)\n3. 最大允许夹角 A_max (5度)\n4. 初始折线点集 P_0...P_N]
    Init --> LoopCondition{迭代次数 < Max\n且\n误差 > 阈值?}
    
    %% 主循环
    LoopCondition -- 是 --> Phase1
    LoopCondition -- 否 --> Output[输出最终折线节点坐标 P]
    Output --> End((结束))

    %% 阶段1：目标吸附
    subgraph Phase1 [阶段 I: 拟合吸附 (最小化面积)]
        direction TB
        CalcTarget[计算每个点 P_i 在曲线 C 上的最近点 T_i]
        MoveToTarget[将 P_i 向 T_i 移动:\n P_i = P_i + w * (T_i - P_i)\n(破坏了长度约束)]
        CalcTarget --> MoveToTarget
    end
    
    Phase1 --> Phase2

    %% 阶段2：后向修正
    subgraph Phase2 [阶段 II: 后向修正 (Backward Reaching)]
        direction TB
        SetEnd[固定尾节点 P_N]
        IterBack[遍历 i 从 N-1 到 0]
        CalcVecBack[计算向量 V = P_i - P_i+1]
        LengthConstBack[长度约束:\n将 V 归一化并缩放至长度 L]
        
        AngleCheckBack{检查夹角?\n(与后一线段)}
        ClampBack[角度钳制:\n若夹角 > A_max\n强制旋转 V 至边界 A_max]
        UpdateBack[更新 P_i 位置:\n P_i = P_i+1 + V]
        
        SetEnd --> IterBack --> CalcVecBack --> LengthConstBack
        LengthConstBack --> AngleCheckBack
        AngleCheckBack -- 超限 --> ClampBack --> UpdateBack
        AngleCheckBack -- 合格 --> UpdateBack
        UpdateBack --> NextBack{i > 0?}
        NextBack -- 是 --> IterBack
    end

    Phase2 --> Phase3

    %% 阶段3：前向修正
    subgraph Phase3 [阶段 III: 前向修正 (Forward Reaching)]
        direction TB
        SetStart[固定头节点 P_0]
        IterFwd[遍历 i 从 0 到 N-1]
        CalcVecFwd[计算向量 V = P_i+1 - P_i]
        LengthConstFwd[长度约束:\n将 V 归一化并缩放至长度 L]
        
        AngleCheckFwd{检查夹角?\n(与前一线段)}
        ClampFwd[角度钳制:\n若夹角 > A_max\n强制旋转 V 至边界 A_max]
        UpdateFwd[更新 P_i+1 位置:\n P_i+1 = P_i + V]
        
        SetStart --> IterFwd --> CalcVecFwd --> LengthConstFwd
        LengthConstFwd --> AngleCheckFwd
        AngleCheckFwd -- 超限 --> ClampFwd --> UpdateFwd
        AngleCheckFwd -- 合格 --> UpdateFwd
        UpdateFwd --> NextFwd{i < N-1?}
        NextFwd -- 是 --> IterFwd
    end

    NextFwd -- 否 --> CalcError[计算总移动误差 Delta]
    CalcError --> LoopCondition

    %% 应用样式
    class Start,End startend;
    class Init,Output,CalcTarget,MoveToTarget,SetEnd,CalcVecBack,LengthConstBack,UpdateBack,SetStart,CalcVecFwd,LengthConstFwd,UpdateFwd,CalcError process;
    class LoopCondition,AngleCheckBack,NextBack,AngleCheckFwd,NextFwd decision;
    class ClampBack,ClampFwd subproc;
```