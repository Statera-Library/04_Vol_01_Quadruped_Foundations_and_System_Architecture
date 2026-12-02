**Volume 01. Quadruped Foundations and System Architecture**

# 08. Safety Architecture

## 08.01 Safety Fundamentals

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

사족보행 점검 로봇(Quadruped Inspection Robot)에서 안전(Safety)은 산업 시설, 인프라 환경 및 사람의 접근이 위험할 수 있는 장소에서 로봇이 작동하기 위한 근본적인 엔지니어링 요구사항이다. 고정형 기계와 달리 사족보행 로봇은 위치, 자세 및 지면 접촉 조건을 지속적으로 변경한다. 따라서 안전 아키텍처(Safety Architecture)는 기계적 움직임, 환경적 불확실성, 인간과의 상호작용 및 자율적 의사결정을 전체 운용 수명주기(Operational Lifecycle)에 걸쳐 고려해야 한다.

로봇 안전 엔지니어링의 주요 목표는 사람, 장비, 인프라 및 주변 환경에 피해가 발생할 가능성과 심각도를 줄이는 것이다. 안전은 개념 설계(Conceptual Design), 부품 선정(Component Selection), 소프트웨어 개발(Software Development), 시스템 통합(System Integration), 현장 배치(Deployment) 및 유지보수(Maintenance) 단계에서 고려되어야 한다. 점검 작업을 정확하게 수행하는 로봇이라도 예측 가능한 운용 조건과 고장 상황에서 동작이 충분히 제어되지 않는다면 운용상 적합하다고 판단할 수 없다.

사족보행 로봇은 동적 보행(Dynamic Locomotion)과 변화하는 지면 접촉 조건에서 발생하는 안전 문제를 가지고 있다. 각 다리는 균형, 접지력 및 차체 안정성에 영향을 미치는 힘을 발생시킨다. 예상하지 못한 지형 변형, 관절 고장 또는 잘못된 움직임 명령은 불안정성과 전도를 유발할 수 있다. 따라서 안전 엔지니어링은 액추에이터 동작, 차체 동역학(Body Dynamics), 접촉력(Contact Forces), 지형 조건 및 안정적인 지지력을 상실했을 때 발생하는 결과 사이의 관계를 고려해야 한다.

산업용 점검 환경에는 로봇 자체의 위험을 넘어서는 다양한 위험 요소가 존재한다. 좁은 통로, 고소 작업대, 계단, 회전 기계, 전기 설비 및 화학 처리 장비는 복잡한 운용 조건을 형성한다. 물, 먼지, 진동, 고온 및 전자기 간섭과 같은 환경적 요인도 시스템의 신뢰성에 영향을 줄 수 있다. 안전한 현장 배치를 위해서는 이러한 위험 요소들이 로봇의 기계, 전기, 센서 및 제어 하위 시스템과 어떻게 상호작용하는지 이해해야 한다.

안전 엔지니어링의 핵심 원칙은 실제 운용에 앞서 위험 요소(Hazard)를 식별하는 것이다. 엔지니어는 로봇이 작업자와 충돌하거나, 고소 작업 공간에서 추락하거나, 설비를 손상시키거나, 보행 중 제어력을 상실할 수 있는 상황을 검토한다. 위험 요소는 잠재적인 결과의 심각도와 해당 상황이 발생할 가능성을 기준으로 평가한다. 이러한 과정은 체계적인 위험성 평가(Risk Assessment)의 기반을 마련하고 적절한 보호 조치를 선정할 수 있도록 한다.

안전 엔지니어링에서는 위험 요소(Hazard), 위험 상황(Hazardous Situation) 및 위험도(Risk)를 구분한다. 위험 요소는 피해를 일으킬 수 있는 잠재적인 원인을 의미하며, 위험 상황은 사람, 자산 또는 환경이 해당 위험 요소에 노출되는 상태를 의미한다. 위험도는 피해가 발생할 가능성과 잠재적인 심각도를 결합하여 평가한다. 이러한 구분을 이해하면 모든 이상 상태를 즉각적인 비상 상황으로 취급하는 오류를 방지하면서 실제로 위험한 조건에 적절한 대응을 적용할 수 있다.

위험 감소(Risk Reduction)는 체계적인 엔지니어링 우선순위에 따라 수행되어야 한다. 설계자는 먼저 본질적으로 안전한 기계 및 시스템 구성을 통해 위험 요소를 제거하도록 노력해야 한다. 제거되지 않은 위험은 보호 기능(Protective Functions), 모니터링 메커니즘(Monitoring Mechanisms) 및 운용 제한(Operational Restrictions)을 통해 관리한다. 작업 지침, 경고 및 운용자 교육은 추가적인 보호 수단을 제공하지만, 적용 가능한 엔지니어링 안전장치를 대체해서는 안 된다. 이러한 우선순위는 비상 상황에만 의존하는 방식보다 사전 예방을 중시한다.

기계적 안전(Mechanical Safety)은 구조적 건전성과 예측 가능한 액추에이터 동작에서 시작된다. 로봇 프레임, 관절, 구동 장치 및 보호 커버는 예상되는 운용 하중과 합리적으로 예측 가능한 외란을 견딜 수 있어야 한다. 끼임 지점(Pinch Points), 노출된 가동 부품 및 날카로운 구조물은 특히 주의해야 한다. 기계 설계에서는 전원이 공급되거나 차단된 상태에서 로봇이 갑자기 무너지거나, 예상치 못하게 움직이거나, 저장된 기계적 에너지를 방출할 가능성도 고려해야 한다.

전기적 안전(Electrical Safety)은 배터리, 전력 분배 회로, 모터 드라이브, 커넥터 및 임베디드 컴퓨팅 하드웨어에서 발생할 수 있는 위험을 다룬다. 과전류, 절연 파괴, 단락 및 열적 이상은 위험한 상황을 초래할 수 있다. 보호 장치와 모니터링 기능은 전기적 고장의 영향을 제한할 수 있도록 설계되어야 한다. 유지보수 절차에서는 저장된 에너지, 예기치 않은 전원 복구 및 전기적 격리로 인해 로봇의 기계적 안정성이 달라질 가능성을 고려해야 한다.

기능 안전(Functional Safety)은 고장이나 위험 조건이 발생했을 때 안전 관련 제어 기능이 위험을 감소시킬 수 있는 능력에 관한 것이다. 사족보행 로봇에서 이러한 기능에는 보호 정지(Protective Stop), 액추에이터 토크 제한(Actuator Torque Limitation), 속도 감시(Speed Monitoring) 및 안전하지 않은 운용 상태의 감지가 포함될 수 있다. 기능을 설계할 때는 고장 감지, 응답 시간, 진단 범위(Diagnostic Coverage) 및 필요한 경우 일반적인 임무 소프트웨어와의 독립성을 고려해야 한다.

안전한 보행(Safe Locomotion)을 위해서는 안정성과 지형 상호작용을 지속적으로 고려해야 한다. 로봇은 일반적인 보행 중에는 균형을 유지하더라도 미끄러운 지면, 예상하지 못한 장애물 또는 급격하게 변하는 경사면을 만나면 불안정해질 수 있다. 보행 제어기(Locomotion Controller)는 속도, 자세, 가속도 및 접촉 조건에 대해 검증된 운용 범위 내에서 작동해야 한다. 이러한 한계를 유지할 수 없는 경우 시스템은 기존의 이동 경로를 무조건 계속 진행하기보다 정의된 위험 감소 상태로 전환해야 한다.

인지 시스템(Perception System)은 장애물, 작업자, 지형 경계 및 잠재적으로 위험한 환경 조건을 감지함으로써 안전에 기여한다. LiDAR, 카메라, 깊이 센서 및 관성 측정 장치는 주변 환경과 로봇 상태에 대한 상호 보완적인 정보를 제공할 수 있다. 그러나 센서의 한계, 가림 현상(Occlusion), 오염 및 동기화 오류도 고려해야 한다. 일반적인 인지 성능만으로 센서나 데이터 처리 경로가 안전 관련 기능에 적합하다고 판단할 수는 없다.

인간-로봇 상호작용(Human-Robot Interaction)은 작업자가 예기치 않게 로봇에 접근하거나 로봇의 움직임 의도를 잘못 이해할 수 있기 때문에 추가적인 요구사항을 발생시킨다. 안전한 운용은 예측 가능한 움직임, 이해하기 쉬운 운용 상태 및 사람과의 적절한 거리 확보에 달려 있다. 시각적 또는 청각적 표시 장치는 로봇의 움직임 의도와 비정상적인 상태를 전달할 수 있다. 사람과 가까운 거리에서 협업하는 작업은 관련 위험이 평가되고 필요한 보호 조치가 검증된 경우에만 허용되어야 한다.

자율적 의사결정(Autonomous Decision-Making)은 인지 모델, 계획 알고리즘 또는 학습된 정책이 불확실한 결과를 생성할 때 안전 문제를 일으킬 수 있다. 인공지능(AI)은 환경 이해 능력을 향상시킬 수 있지만 잘못된 분류나 부적절한 행동을 생성할 가능성도 있다. 따라서 안전 관련 제약 조건(Safety-Related Constraints)은 자율 기능의 권한을 제한해야 한다. 점검 목표를 달성할 수 있다는 이유만으로 임무 지능(Mission Intelligence)이 보호 메커니즘을 무시하도록 허용해서는 안 된다.

통신 신뢰성(Communication Reliability)은 원격으로 감독되는 사족보행 로봇에서 중요한 고려사항이다. 무선 통신 중단, 과도한 지연 시간(Latency), 손상된 명령 또는 운용자와의 연결 상실은 운용 제어에 영향을 줄 수 있다. 시스템은 통신이 불가능하거나 신뢰할 수 없는 상태가 되었을 때 어떻게 동작할 것인지 정의해야 한다. 운용 환경에 따라 적절한 대응은 제어된 정지(Controlled Stop), 안정적인 자세 유지 또는 사전에 검증된 복구 절차의 실행을 포함할 수 있다.

비상 정지(Emergency Stop)는 필수적인 보호 기능이지만, 사족보행 로봇의 정지는 단순히 모터 전원을 차단하는 것보다 복잡한 고려가 필요하다. 특히 계단이나 고소 작업 공간에서는 즉각적인 토크 제거가 로봇의 붕괴를 유발할 수 있다. 비상 정지 동작은 실제 위험 요소와 사용 가능한 제동 또는 지지 메커니즘을 고려하여 설계되어야 한다. 선정된 대응 방식은 제어력과 안정성을 갑자기 상실함으로써 더 심각한 결과를 초래하지 않으면서 전체적인 위험을 감소시켜야 한다.

안전 구역(Safety Zones)은 정의된 조건에서 로봇의 이동이 허용되는 공간적 또는 운용적 경계를 설정한다. 이러한 경계는 작업자의 존재, 설비와의 거리, 지형 형상 또는 점검 요구사항에 따라 달라질 수 있다. 로봇이 접근 제한 구역에 접근하면 속도를 줄이거나, 경로를 변경하거나, 정지해야 할 수 있다. 안전 구역의 적용은 위치 추정 불확실성(Localization Uncertainty), 정지 거리(Stopping Distance), 센서의 한계 및 운용 중 환경 조건이 변경될 가능성을 고려해야 한다.

현장 안전(Field Safety)은 엔지니어링 보호 기능을 실제 운용 절차와 현장 관리로 확장한다. 운용자는 허용된 이동 경로, 환경적 제한사항, 비상 대응 방법 및 자율 기능의 한계를 이해해야 한다. 임무를 시작하기 전 수행하는 사전 배치 점검(Predeployment Inspection)을 통해 주요 구성요소와 보호 메커니즘이 정상적으로 작동하는지 확인해야 한다. 특히 로봇이 익숙하지 않은 시설이나 위험한 산업 공정이 존재하는 장소에 진입하는 경우 현장별 위험 요소를 검토해야 한다.

사이버보안(Cybersecurity)과 물리적 안전(Physical Safety)은 로봇의 동작이 네트워크 기반 소프트웨어, 원격 명령 및 디지털 설정 데이터에 의존하기 때문에 점점 더 밀접하게 연결되고 있다. 무단 접근이나 소프트웨어 침해는 위험한 움직임을 유발하거나 보호 기능을 비활성화할 수 있다. 안전한 인증(Authentication), 통제된 소프트웨어 업데이트, 통신 무결성(Communication Integrity) 및 설정 관리(Configuration Management)는 운용 안전을 뒷받침한다. 사이버보안 조치는 독립적인 물리적 보호 장치와 기능적 안전장치를 대체하는 것이 아니라 이를 보완해야 한다.

안전 검증 및 확인(Safety Verification and Validation)은 보호 조치가 의도한 대로 작동한다는 증거를 제공한다. 검증(Verification)은 구현된 기능이 명시된 요구사항을 충족하는지 확인하는 과정이며, 확인(Validation)은 완성된 시스템이 의도된 운용 조건과 위험을 적절하게 다루는지 평가하는 과정이다. 시험에는 정상 운용뿐 아니라 예측 가능한 오사용, 구성요소 고장, 센서 성능 저하, 통신 장애 및 대표적인 환경적 외란이 포함되어야 한다.

안전 표준(Safety Standards)은 위험성 평가, 보호 설계 및 기능 안전 엔지니어링을 위한 체계적인 방법을 제공한다. ISO 12100, ISO 13849 및 IEC 61508과 같은 프레임워크는 시스템 분류와 적용 분야에 따라 로봇 개발의 관련 측면에 참고할 수 있다. 다만 해당 표준의 적용 가능성은 별도로 평가해야 하며, 무조건적으로 적용된다고 가정해서는 안 된다. 개별 표준을 준수했다는 사실만으로 완전한 자율 사족보행 점검 로봇 시스템이 모든 산업 환경에서 안전하다고 보장할 수는 없다.

안전은 초기 개발 단계에서 완성되는 단일 기능이 아니라 전체 수명주기에 걸친 책임이다. 소프트웨어, 탑재 하중(Payload), 지형 조건, 운용 절차 또는 자율 기능의 변경은 새로운 위험 요소를 발생시킬 수 있다. 사고 기록, 유지보수 관찰 결과, 현장 측정 데이터 및 검증 결과는 지속적인 위험 재평가에 반영되어야 한다. 성숙한 안전 아키텍처는 식별된 위험 요소, 보호 요구사항, 구현된 기능 및 입증된 운용 증거 사이의 추적성을 유지한다.

## 08.02 Risk Assessment

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

위험성 평가(Risk Assessment)는 사족보행 점검 로봇(Quadruped Inspection Robot)과 관련된 위험 요소를 식별하고, 잠재적인 결과를 추정하며, 해당 위험이 허용 가능한 수준인지 판단하기 위한 체계적인 엔지니어링 프로세스(Systematic Engineering Process)이다. 고정형 산업 장비와 달리 사족보행 로봇은 동적 움직임(Dynamic Movement)과 불확실한 환경과의 지속적인 상호작용을 통해 작동한다. 따라서 위험성 평가에서는 기계적 동작, 자율적 의사결정, 사람의 위험 노출 및 변화하는 운용 조건을 종합적으로 고려해야 한다.

위험성 평가의 목적은 발생 가능한 모든 고장을 제거하는 것이 아니라 위험을 허용 가능한 수준으로 감소시키기 위한 합리적이고 입증 가능한 근거를 마련하는 것이다. 엔지니어는 위험 사건(Hazardous Event)이 어떻게 발생할 수 있는지, 누구 또는 무엇이 영향을 받을 수 있는지, 어떤 보호 조치(Protective Measures)가 잠재적인 피해를 줄일 수 있는지 검토한다. 이러한 평가는 시스템 요구사항(System Requirements), 운용 제한사항(Operational Limitations), 안전 기능(Safety Functions) 및 검증 활동(Validation Activities)을 일관된 엔지니어링 프로세스로 연결한다.

위험성 평가는 로봇 시스템의 경계(System Boundaries)와 의도된 운용 조건(Intended Operating Conditions)을 정의하는 것에서 시작된다. 이러한 경계에는 로봇의 크기, 탑재 하중 용량(Payload Capacity), 보행 능력(Locomotion Capabilities), 환경적 제한사항, 자율화 수준(Autonomy Levels) 및 예상되는 인간과의 상호작용이 포함된다. 또한 정상적인 점검 임무 외부에서도 위험이 발생할 수 있으므로 유지보수, 운송, 충전, 복구 절차 및 합리적으로 예측 가능한 오사용(Reasonably Foreseeable Misuse)을 고려해야 한다.

위험 요소 식별(Hazard Identification)은 인명 피해, 장비 손상, 환경 오염 및 운용 중단을 초래할 수 있는 잠재적인 원인을 조사하는 과정이다. 사족보행 로봇의 대표적인 위험 요소에는 충돌, 추락, 제어되지 않은 관절 움직임, 전기적 고장, 배터리 과열 및 균형 상실이 포함된다. 산업용 점검 임무에서는 고소 구조물, 위험 물질, 가동 중인 기계, 출입이 제한된 통로 및 불안정한 지면 조건과 관련된 추가적인 위험 요소도 고려해야 한다.

위험 상황(Hazardous Situation)은 사람, 장비 또는 주변 환경이 식별된 위험 요소에 노출되는 경우에 발생한다. 예를 들어 로봇이 고소 작업대 근처를 보행하는 상황은 잠재적인 추락 위험(Falling Hazard)을 나타내며, 작업대 아래에 작업자가 존재하는 경우 추가적인 위험 노출 상황(Exposure Scenario)이 형성된다. 위험 요소와 위험 상황을 구분하면 엔지니어는 실제 피해가 발생할 수 있는 구체적인 조건을 평가할 수 있다.

위험 추정(Risk Estimation)은 잠재적인 피해의 심각도(Severity)와 해당 피해가 발생할 가능성(Likelihood)을 고려한다. 심각도는 경미한 장비 손상부터 심각한 인명 피해 또는 치명적인 결과까지 다양하게 나타날 수 있다. 발생 가능성은 위험 노출 빈도(Exposure Frequency), 위험 사건 발생 확률 및 피해를 회피하거나 제한할 수 있는 가능성에 따라 달라진다. 이러한 요소는 로봇의 신뢰성에 대한 주관적인 가정보다 일관된 평가 기준을 사용하여 분석해야 한다.

정성적 위험 매트릭스(Qualitative Risk Matrix)는 초기 개발 단계에서 위험 추정 결과를 체계적으로 정리하는 실용적인 방법을 제공한다. 이러한 매트릭스는 심각도와 발생 가능성을 정의된 범주로 분류하고 이를 결합하여 상대적인 위험 수준(Relative Risk Level)을 결정한다. 위험 매트릭스는 우선순위 설정에 유용하지만 사고 발생 확률을 정확하게 예측하지는 못한다. 평가 결과는 범주 정의, 근거 자료 및 엔지니어링 판단의 일관성에 따라 달라진다.

정량적 위험성 평가(Quantitative Risk Assessment)는 충분한 신뢰성 데이터(Reliability Data)와 운용 증거(Operational Evidence)가 확보된 경우 적절하게 적용할 수 있다. 엔지니어는 고장 발생 빈도(Failure Frequency), 위험 노출 시간(Exposure Duration) 및 특정 위험 사건의 발생 확률을 추정할 수 있다. 그러나 수치적 정밀도가 반드시 높은 확실성을 의미하지는 않는다. 제한적인 현장 데이터, 변화하는 운용 환경 및 소프트웨어와 하드웨어 사이의 상호작용은 계산된 위험 추정값에 상당한 불확실성을 발생시킬 수 있다.

시나리오 기반 분석(Scenario-Based Analysis)은 위험 사건이 여러 조건의 상호작용으로 발생하는 경우가 많은 사족보행 로봇에서 특히 중요하다. 로봇은 무거운 점검 탑재물을 운반하면서 회전 동작을 수행하는 도중 미끄러운 지면을 만날 수 있다. 이때 발생하는 접지력 상실(Loss of Traction)은 균형, 충돌 가능성 및 복구 능력에 영향을 줄 수 있다. 복합 시나리오를 평가하면 개별 구성요소를 독립적으로 분석할 때 발견하지 못하는 위험을 식별할 수 있다.

기계적 위험성 평가(Mechanical Risk Assessment)는 로봇의 구조물과 액추에이터(Actuator)에 관련된 힘, 움직임 및 저장된 에너지를 고려한다. 관절 움직임은 압착 또는 끼임 위험(Crushing or Trapping Hazards)을 발생시킬 수 있으며, 갑작스러운 자세 변화는 예상하지 못한 차체 움직임을 유발할 수 있다. 엔지니어는 액추에이터 토크, 관절 속도, 구조적 파손 및 전원 차단의 결과를 검토해야 한다. 특히 능동적인 지지력(Active Support)을 상실한 후 로봇이 무너질 가능성에 주의를 기울여야 한다.

보행 위험성 평가(Locomotion Risk Assessment)는 지형 조건과 로봇 안정성 사이의 관계를 평가한다. 경사면, 계단, 느슨한 자갈, 젖은 표면 및 불연속적인 지면 접촉은 미끄러짐이나 추락 가능성을 증가시킬 수 있다. 평가에서는 무게중심 이동(Center-of-Mass Movement), 지지 기하학적 구조(Support Geometry), 마찰 불확실성(Friction Uncertainty) 및 복구 능력의 한계를 고려해야 한다. 안전 운용 범위(Safe Operating Envelope)는 이론적인 안정성 가정에만 의존하지 않고 대표적인 시험을 통해 설정해야 한다.

인간 위험 노출 평가(Human Exposure Assessment)는 점검, 유지보수 또는 비상 개입 과정에서 작업자가 로봇과 어떻게 접촉하거나 마주칠 수 있는지 검토한다. 작업자는 사각지대(Blind Spot)에서 접근하거나 계획된 이동 경로에 진입하거나 고장 난 로봇을 직접 안정시키려고 시도할 수 있다. 위험 추정에서는 인간의 행동, 가시성, 반응 시간 및 경고 장치의 효과를 고려해야 한다. 운용 절차는 예상하지 못한 로봇 움직임에 작업자가 항상 올바르게 대응할 것이라고 가정해서는 안 된다.

전기 및 열적 위험성 평가(Electrical and Thermal Risk Assessment)는 배터리, 전력 분배 시스템(Power Distribution System), 모터 제어기(Motor Controller) 및 온보드 컴퓨팅 장비(Onboard Computing Equipment)를 대상으로 한다. 잠재적인 위험 사건에는 단락, 과열, 절연 파괴 및 제어되지 않은 에너지 방출이 포함된다. 배터리 관련 위험은 충전, 운송 및 손상된 배터리 팩 취급 과정에서 특히 주의해야 한다. 보호 조치는 발생 가능한 고장 시나리오와 검증된 운용 한계에 따라 선정해야 한다.

인지 관련 위험성 평가(Perception-Related Risk Assessment)는 환경을 잘못 해석했을 때 발생하는 결과를 평가한다. 카메라는 조명 부족의 영향을 받을 수 있으며, 라이다(LiDAR)와 깊이 센서(Depth Sensor)는 가림 현상(Occlusion), 오염 또는 반사 특성이 복잡한 표면으로 인해 성능이 저하될 수 있다. 잘못된 장애물 감지나 지형 분류는 안전하지 않은 주행 의사결정을 초래할 수 있다. 엔지니어는 감지 한계, 센서 성능 저하 및 불확실한 인지 결과에 의존할 때 발생하는 결과를 평가해야 한다.

인공지능(Artificial Intelligence)은 학습된 모델(Learned Model)이 훈련 데이터 분포(Training Distribution)를 벗어난 조건에서 예측하기 어려운 동작을 보일 수 있기 때문에 추가적인 위험 요소를 발생시킨다. 잘못된 분류, 부적절한 행동 권고 또는 추론 지연(Inference Delay)은 로봇의 동작에 영향을 줄 수 있다. 위험성 평가에서는 모델 불확실성(Model Uncertainty), 환경적 분포 변화(Distribution Shift) 및 인공지능 출력과 운동 제어기(Motion Controller) 사이의 상호작용을 고려해야 한다. 안전 필수 의사결정(Safety-Critical Decision)은 독립적으로 검증된 보호 메커니즘에 의해 제한되어야 한다.

통신 위험성 평가(Communication Risk Assessment)는 무선 통신 중단, 네트워크 지연 시간(Network Latency), 손상된 메시지 및 승인되지 않은 명령 전송을 고려한다. 원격 감독(Remote Supervision) 상태에서 작동하는 로봇은 이동 중 명령 전달이 지연되거나 연결이 끊어지면 위험한 상태에 놓일 수 있다. 엔지니어는 통신 고장 시나리오를 정의하고 적절한 대체 동작(Fallback Behavior)을 평가해야 한다. 필요한 대응 방식은 지형, 자세, 주변 작업자 및 로컬 제어 기능(Local Control Functions)의 가용성에 따라 달라진다.

위험 감소 조치(Risk Reduction Measures)는 본질적으로 안전한 설계(Inherently Safer Design), 보호 시스템(Protective Systems) 및 보완적인 운용 통제(Supplementary Operational Controls)를 우선순위에 따라 적용해야 한다. 기계적 재설계는 노출된 끼임 지점을 제거할 수 있으며, 보호 제어 기능은 위험한 움직임을 제한할 수 있다. 경고, 교육 및 접근 제한은 남아 있는 위험 노출을 관리한다. 각 조치는 실제 효과뿐 아니라 새로운 위험 요소를 발생시킬 가능성도 평가해야 한다.

잔여 위험(Residual Risk)은 보호 조치를 구현한 후에도 남아 있는 위험을 의미한다. 엔지니어는 이러한 위험이 적용 가능한 허용 기준(Acceptance Criteria)을 충족하는지, 추가적인 위험 감소가 합리적으로 실행 가능한지 판단해야 한다. 잔여 위험은 문서화하여 운용자, 유지보수 담당자 및 현장 배치 조직에 전달해야 한다. 위험 수용 결정(Risk Acceptance Decision)은 성공적인 시험만으로 완전한 안전성이 입증되었다고 가정하기보다 명시적인 근거를 바탕으로 이루어져야 한다.

위험성 평가는 위험 요소, 위험 상황, 위험 추정값, 보호 조치 및 검증 증거를 연결하는 추적 가능한 엔지니어링 기록(Traceable Engineering Record)으로 유지되어야 한다. 위험 요소 기록부(Hazard Log)와 안전 요구사항 기록(Safety Requirement Records)은 이러한 추적성을 지원한다. 식별된 각 위험에는 책임 담당자(Accountable Owner)와 문서화된 대응 결정(Treatment Decision)이 있어야 한다. 시스템 구성 변경(Configuration Change)이 발생하면 이전에 수용한 위험이 여전히 유효한지 검토해야 한다.

검증 및 유효성 확인(Verification and Validation)은 위험 감소 조치가 의도한 효과를 달성한다는 증거를 제공한다. 시험에서는 센서 고장, 액추에이터 이상, 통신 손실 및 예상하지 못한 지형 상호작용을 포함한 대표적인 위험 시나리오를 재현해야 한다. 시뮬레이션(Simulation)은 시나리오 탐색을 지원할 수 있지만, 실제 환경에서의 동작이 안전 성능을 결정하는 경우 물리적 시험(Physical Testing)이 필요하다. 시험 범위(Test Coverage)는 식별된 위험의 심각도와 불확실성을 반영해야 한다.

위험성 평가는 개념 설계(Conceptual Design)부터 현장 배치(Field Deployment) 및 최종 폐기(Decommissioning)에 이르기까지 반복적으로 수행되는 프로세스이다. 새로운 탑재물, 소프트웨어 업데이트, 운용 환경 및 자율 기능은 시스템의 위험 특성(Hazard Profile)을 변화시킬 수 있다. 현장 사고, 아차 사고(Near Miss), 유지보수 기록 및 운용 측정 데이터는 관련성이 있을 때 위험 재평가를 유발해야 한다. 성숙한 위험성 평가 프로세스는 엔지니어링 증거와 안전한 로봇 운용에 관한 의사결정을 지속적으로 연결한다.

## 08.03 Functional Safety

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

기능 안전(Functional Safety)은 안전 관련 제어 시스템(Safety-Related Control System)이 위험한 조건과 예측 가능한 고장에 올바르게 대응하도록 보장하는 핵심 엔지니어링 분야이다. 사족보행 점검 로봇(Quadruped Inspection Robot)에서 기능 안전은 보행이 액추에이터의 협조 제어(Coordinated Actuator Control), 지속적인 균형 조절(Continuous Balance Regulation) 및 환경 인지(Environmental Perception)에 의존하기 때문에 기존 산업 기계의 범위를 넘어선다. 안전 기능은 일반적인 내비게이션, 인공지능 또는 임무 소프트웨어가 잘못 작동하는 상황에서도 효과적으로 유지되어야 한다.

기능 안전의 근본적인 목표는 전기, 전자 및 프로그램 가능한 전자 시스템(Electrical, Electronic, and Programmable Electronic Systems)에 구현된 신뢰할 수 있는 안전 관련 기능을 통해 위험을 감소시키는 것이다. 이러한 기능은 운용 조건을 감시하고, 위험한 이상 상태를 감지하며, 필요한 경우 보호 대응(Protective Response)을 시작한다. 기능 안전은 고장이 절대로 발생하지 않는다는 것을 보장하지 않는다. 대신 특정 고장이 허용할 수 없는 결과로 이어지는 것을 방지하기 위한 요구사항을 수립한다.

기능 안전 요구사항(Functional Safety Requirements)은 체계적인 위험 요소 식별(Hazard Identification)과 위험성 평가(Risk Assessment)에서 도출된다. 엔지니어는 어떤 위험 상황에 자동 보호 기능이 필요한지 판단하고 필요한 안전 기능을 정의한다. 각 기능에는 명확하게 규정된 작동 조건(Triggering Condition), 대응 동작(Response Behavior), 최대 허용 응답 시간(Maximum Allowable Response Time) 및 의도된 안전 상태(Safe State)가 있어야 한다. 요구되는 안전 무결성 수준(Safety Integrity Level)은 잠재적 피해의 심각도, 위험 노출 조건 및 적용 가능한 위험 감소 목표에 따라 결정된다.

안전 기능(Safety Function)은 특정 위험 사건을 예방하거나 감소시키기 위해 정의된 제어 동작을 의미한다. 대표적인 예로는 관절 토크 제한(Joint Torque Limitation), 로봇 속도 감시(Velocity Supervision), 과도한 차체 기울기 감지(Excessive Body Inclination Detection) 및 보호 정지(Protective Stop)가 있다. 이러한 기능은 식별된 위험 요소와 문서화된 안전 요구사항에 직접 연결되어야 한다. 기능의 효과는 정상적인 제어기 성능만으로 가정해서는 안 되며 실제 운용 조건에서 평가되어야 한다.

안전 관련 제어 아키텍처(Safety-Related Control Architecture)는 일반적으로 감지 요소(Sensing Elements), 처리 논리(Processing Logic) 및 최종 제어 요소(Final Control Elements)로 구성된다. 센서는 관련 운용 조건을 식별하고, 안전 논리는 보호 개입이 필요한지 판단한다. 액추에이터 제어기, 브레이크 또는 전력 차단 장치는 이에 따른 대응을 실행한다. 이러한 연결 구조의 모든 구성요소는 전체 안전 기능의 신뢰성, 진단 능력(Diagnostic Capability) 및 응답 시간에 영향을 미칠 수 있다.

기본적인 아키텍처 원칙은 위험성 평가에서 요구하는 경우 일반 운용 제어(Operational Control)와 안전 관련 제어(Safety-Related Control)를 분리하는 것이다. 내비게이션 계획기(Navigation Planner), 점검 애플리케이션(Inspection Application) 및 인공지능 모델은 이동 명령을 생성할 수 있지만, 안전 메커니즘은 위험한 동작을 제한하거나 무효화할 수 있어야 한다. 이러한 분리는 단일 소프트웨어 결함이 임무 수행 기능과 이를 감독하는 보호 기능을 동시에 손상시킬 가능성을 줄인다.

기능 안전 무결성(Functional Safety Integrity)은 시스템과 의도된 사용 목적에 적용 가능한 경우 IEC 61508 및 ISO 13849와 같은 프레임워크를 사용하여 평가한다. 안전 무결성 수준(Safety Integrity Level, SIL)과 성능 수준(Performance Level, PL)은 안전 관련 신뢰성을 규정하고 평가하기 위한 서로 다른 방법을 제공한다. 이러한 등급은 제품 사양만을 근거로 부여해서는 안 되며 적절한 분석을 통해 결정해야 한다. 또한 이러한 등급을 사용한다고 해서 사족보행 로봇 전체 시스템의 인증이 자동으로 성립하는 것은 아니다.

고장 감지(Fault Detection)는 보호 기능이 필요한 순간까지 위험한 고장이 드러나지 않을 수 있기 때문에 필수적이다. 진단 메커니즘(Diagnostic Mechanisms)은 센서 측정값의 타당성(Sensor Plausibility), 통신 무결성(Communication Integrity), 프로세서 실행 상태, 메모리 일관성(Memory Consistency) 및 액추에이터 피드백을 감시할 수 있다. 감지된 고장은 잠재적인 결과에 적합한 사전 정의 대응을 유발해야 한다. 진단 범위(Diagnostic Coverage)는 여러 구성요소에 동시에 영향을 미칠 수 있는 고장을 포함하여 실제 발생 가능한 고장 형태를 기준으로 평가해야 한다.

이중화(Redundancy)는 독립적인 채널이 동일하거나 상호 보완적인 안전 정보를 제공할 때 고장 허용 능력(Fault Tolerance)을 향상시킬 수 있다. 이중 센싱 경로(Dual Sensing Paths), 독립적인 처리 장치(Independent Processing Units) 및 감시되는 제어 출력(Monitored Control Outputs)은 개별 구성요소에 대한 의존도를 줄일 수 있다. 그러나 복제된 채널이 공통적인 취약점을 공유한다면 이중화의 효과는 제한된다. 전원 고장, 환경적 외란, 동일한 소프트웨어 결함 및 통신 의존성은 공통 원인 고장(Common-Cause Failure)의 관점에서 검토해야 한다.

시간 요구사항(Timing Requirements)은 동적 움직임 중 위험한 상황이 빠르게 발생할 수 있는 사족보행 로봇에서 특히 중요하다. 안전 응답 시간(Safety Response Time)에는 센서 데이터 획득, 신호 처리, 고장 감지, 통신 및 액추에이터 개입 시간이 포함된다. 엔지니어는 정의된 보호 조건에 도달하기까지 필요한 전체 시간을 평가해야 한다. 과도한 지연은 보호 대응이 효과를 발휘하기 전에 충돌, 균형 상실 또는 제어되지 않은 움직임이 발생하도록 만들 수 있다.

안전 상태 정의(Safe-State Definition)는 다리형 로봇(Legged Robot)에서 고정형 산업 장비보다 복잡하다. 액추에이터 토크를 제거하면 명령된 움직임은 중단될 수 있지만 로봇 차체를 지지하는 데 필요한 힘도 사라질 수 있다. 자세와 지형에 따라 제어된 웅크림 자세(Controlled Crouch), 기계적으로 지지되는 자세(Mechanically Supported Position) 또는 안정화 유지(Maintained Stabilization)가 더 안전한 결과를 제공할 수 있다. 안전 상태는 특정 위험 요소에 맞게 정의하고 예측 가능한 고장 조건에서 검증해야 한다.

보호 정지(Protective Stopping)는 제어된 감속(Controlled Deceleration), 움직임 억제(Motion Inhibition) 및 비상 개입(Emergency Intervention)을 구분해야 한다. 제어 정지(Controlled Stop)는 속도를 줄이는 동안 균형을 유지할 수 있지만, 특정 전기적 위험에서는 즉각적인 구동 장치 차단(Drive Shutdown)이 필요할 수 있다. 비상 정지 기능(Emergency-Stop Function)은 평가된 위험과 적용 가능한 요구사항에 따라 설계되어야 한다. 평지, 계단, 경사면 및 고소 구조물에서 하나의 정지 전략이 모두 안전하다고 가정할 수는 없다.

액추에이터 안전 감시(Actuator Safety Supervision)는 과도한 토크, 예상하지 못한 관절 움직임 및 구동 제어기 고장의 결과를 다룬다. 감시 기능은 명령된 관절 위치, 속도, 전류 및 토크를 실제 측정값과 비교할 수 있다. 상당한 편차는 기계적 장애, 피드백 고장 또는 제어력 상실을 나타낼 수 있다. 보호 대응은 개별 관절에서 발생하는 즉각적인 위험뿐 아니라 전신 안정성(Whole-Body Stability)에 미치는 영향도 고려해야 한다.

센서 관련 기능 안전(Sensor-Related Functional Safety)은 높은 인지 정확도(Perception Accuracy) 이상의 요구사항을 가진다. 안전 관련 센싱(Safety-Related Sensing)은 할당된 보호 기능에 필요한 충분한 무결성(Integrity), 가용성(Availability) 및 고장 감지 능력을 제공해야 한다. 환경 센서는 오염, 가림 현상(Occlusion) 또는 가시성 저하의 영향을 받을 수 있으며, 관성 센서(Inertial Sensor)는 바이어스(Bias)나 일관되지 않은 측정값을 발생시킬 수 있다. 안전 논리는 중요한 정보의 신뢰성이 저하된 상황을 인식하고 적절하게 제한된 운용 상태로 전환해야 한다.

인공지능(Artificial Intelligence)은 학습된 모델(Learned Model)이 결정론적 동작(Deterministic Behavior)이나 명확하게 입증 가능한 고장 특성을 제공하지 못할 수 있기 때문에 추가적인 문제를 발생시킨다. 인공지능 기반 인지 및 계획은 운용 의사결정을 지원할 수 있지만 안전 필수 제어 권한(Safety-Critical Authority)은 독립적으로 정당성이 입증된 제약 조건을 따라야 한다. 실행 시간 감시(Runtime Monitoring), 운용 범위 제한(Operating-Envelope Restrictions) 및 결정론적 보호 논리(Deterministic Protective Logic)는 불확실한 인공지능 출력이 직접 위험한 액추에이터 명령을 생성하는 것을 방지하는 데 도움이 된다.

통신 인터페이스(Communication Interfaces)는 분산 제어기(Distributed Controllers) 사이에서 교환되는 안전 관련 정보의 무결성을 유지해야 한다. 메시지 손상(Message Corruption), 과도한 지연 시간, 반복 명령 및 연결 손실은 보호 기능을 약화시킬 수 있다. 통신 감시(Communication Supervision)는 요구되는 안전 무결성에 적합한 순서 감시(Sequence Monitoring), 시간 초과 감지(Timeouts), 무결성 검사(Integrity Checks) 및 고장 대응을 사용할 수 있다. 일반적인 네트워크 신뢰성을 검증된 안전 통신(Safety Communication)과 동일하게 취급해서는 안 된다.

기능 안전 개발(Functional Safety Development)에는 엄격한 요구사항 관리(Requirements Management)와 구성 관리(Configuration Control)가 필요하다. 안전 요구사항은 식별된 위험 요소, 아키텍처 결정, 구현 산출물(Implementation Artifacts) 및 검증 증거(Verification Evidence)와 추적 가능하게 연결되어야 한다. 소프트웨어 수정, 액추에이터 교체, 센서 변경 및 운용 한계 업데이트는 이전에 검증된 기능에 영향을 미칠 수 있다. 따라서 변경된 시스템 구성을 현장 운용에 적용하기 전에 변경 영향 분석(Change Impact Analysis)이 필요하다.

검증(Verification)은 개별 안전 기능이 명시된 설계 요구사항을 충족하는지 확인한다. 관련 활동에는 코드 검토(Code Review), 정적 분석(Static Analysis), 고장 주입(Fault Injection), 인터페이스 시험(Interface Testing) 및 시간 측정(Timing Measurements)이 포함될 수 있다. 유효성 확인(Validation)은 구현된 보호 기능이 의도된 운용 환경에서 위험을 충분히 감소시키는지 판단한다. 시험에는 대표적인 보행 조건, 센서 성능 저하, 통신 고장 및 예측 가능한 외란의 복합적인 상황이 포함되어야 한다.

기능 안전은 현장 배치 이후에도 유지보수(Maintenance), 진단(Diagnostics) 및 운용 절차(Operational Procedures)에 의존한다. 정기 점검(Periodic Inspection)을 통해 보호 장치, 센서 채널, 액추에이터 감시 기능 및 비상 제어 장치가 정상적으로 작동하는지 확인해야 한다. 진단 이벤트(Diagnostic Events)와 예상하지 못한 보호 개입은 원인 조사를 위해 기록해야 한다. 유지보수 담당자는 전력 차단(Power Isolation), 소프트웨어 업데이트 및 기계적 조정이 안전 관련 동작에 어떤 영향을 미칠 수 있는지 이해해야 한다.

성숙한 기능 안전 아키텍처(Mature Functional Safety Architecture)는 위험성 평가, 독립적인 보호 제어(Independent Protective Control), 고장 진단(Fault Diagnostics), 검증된 안전 상태 전환(Validated Safe-State Transitions) 및 수명주기 증거 관리(Lifecycle Evidence Management)를 통합한다. 그 목적은 이상 상태가 발생할 때마다 단순히 로봇을 정지시키는 것이 아니라 위험한 조건에서 예측 가능하고 위험을 감소시키는 대응이 이루어지도록 보장하는 것이다. 사족보행 점검 로봇의 기능 안전은 동적 보행, 환경적 불확실성 및 시스템 고장에도 불구하고 보호 동작이 신뢰성 있게 유지될 때 달성된다.

## 08.04 Safety Zones

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

안전 구역(Safety Zones)은 사족보행 점검 로봇(Quadruped Inspection Robot)이 사람, 장비, 위험 구조물 및 접근 제한 환경 주변에서 이동하는 방식을 규제하는 공간적·운용적 경계(Spatial and Operational Boundaries)를 정의한다. 고정형 산업 기계와 달리 사족보행 로봇은 위치, 방향 및 지지 구성을 지속적으로 변경한다. 따라서 안전 구역 설계(Safety Zone Design)는 동적 움직임, 환경적 불확실성, 정지 능력 및 예상하지 못한 로봇 동작의 잠재적인 결과를 고려해야 한다.

안전 구역의 주요 목적은 위험한 로봇 움직임과 유해한 환경 조건에 대한 노출을 줄이는 것이다. 안전 구역은 지정된 상황에서 이동이 허용되거나 제한되거나 금지되는 영역을 설정한다. 이러한 경계는 물리적 장벽(Physical Barriers), 센서 관측(Sensor Observations), 디지털 지도(Digital Maps) 또는 운용 규칙(Operational Rules)에 따라 결정될 수 있다. 효과적인 안전 구역 관리(Zone Management)는 환경 인식(Environmental Awareness)을 보호 제어 기능(Protective Control Functions) 및 문서화된 위험 감소 요구사항(Risk Reduction Requirements)과 연결한다.

안전 구역 요구사항(Safety Zone Requirements)은 위험 요소 식별(Hazard Identification)과 위험성 평가(Risk Assessment)에서 도출된다. 엔지니어는 발생 가능한 충돌, 추락 사고, 불안정한 지형 및 주변 기계나 작업자와의 상호작용을 평가한다. 각 위험 상황(Hazardous Situation)에 따라 필요한 안전 이격 거리(Separation Distance), 운용 제한사항(Operating Restrictions) 및 보호 대응(Protective Response)이 결정된다. 안전 구역의 크기는 임의의 기하학적 경계나 정상적인 로봇 성능에 대한 가정보다 실제 발생 가능한 고장 시나리오를 반영해야 한다.

일반적인 안전 구역 아키텍처(Safety Zone Architecture)는 정상 운용 구역(Normal Operating Areas), 주의 구역(Caution Regions), 보호 개입 구역(Protective Intervention Areas) 및 진입 금지 구역(Prohibited Spaces)을 구분한다. 정상 운용 구역에서는 검증된 운용 한계 내에서 이동이 허용되며, 주의 구역에서는 속도 감소 또는 강화된 감시가 필요할 수 있다. 보호 개입 구역에서는 위험 감소 동작이 실행되고, 진입 금지 구역에서는 승인된 임무 계획이 위험한 장소로 의도적으로 진입하지 못하도록 제한한다.

안전 구역은 고정된 지리적 경계(Fixed Geographic Boundaries) 또는 로봇 주변에서 동적으로 갱신되는 영역(Dynamically Updated Regions)으로 표현할 수 있다. 고정 구역은 개방된 구덩이, 전기 설비 및 접근이 제한된 기계 구역과 같은 영구적인 위험 요소에 유용하다. 동적 구역(Dynamic Zones)은 이동하는 작업자, 차량 및 변화하는 장애물을 고려한다. 두 가지 접근 방식을 결합하면 로봇이 지속적인 인프라 제약을 준수하면서 일시적인 환경 변화에도 적응할 수 있다.

동적 안전 구역(Dynamic Safety Zone)의 크기는 로봇 속도(Robot Velocity), 응답 시간(Response Time), 제동 능력(Braking Capability) 및 위치 추정 불확실성(Localization Uncertainty)에 따라 달라진다. 일반적으로 로봇의 속도가 높을수록 위험을 감지하고 보호 상태에 도달하기 위한 추가 공간이 필요하다. 엔지니어는 센싱, 처리, 통신 및 액추에이터 개입을 포함한 전체 응답 과정(Response Chain)을 고려해야 한다. 정지 거리(Stopping Distance)는 이상적인 운동 가정만으로 계산하지 않고 대표적인 지형과 탑재 하중 조건에서 검증해야 한다.

사족보행 이동(Quadruped Locomotion)은 정지 성능이 보행 위상(Gait Phase), 자세(Posture) 및 지면 접촉(Ground Contact)에 따라 달라지기 때문에 추가적인 고려가 필요하다. 특히 회전하거나 경사면을 내려가는 동안 로봇은 안전하게 감속하기 위해 여러 차례의 협조된 발걸음(Coordinated Steps)이 필요할 수 있다. 즉각적인 토크 제거(Torque Removal)는 위험을 감소시키기보다 불안정성을 유발할 수 있다. 따라서 안전 구역 계산에서는 제어된 정지 궤적(Controlled Stopping Trajectories)과 보호 개입 중 균형을 유지하는 데 필요한 공간을 고려해야 한다.

사람 감지 구역(Human Detection Zones)은 로봇 운용 중 충돌과 위험한 근접 상황의 발생 가능성을 줄이기 위해 설정된다. 카메라, 라이다(LiDAR) 및 기타 환경 센서는 로봇의 이동 경로에 접근하는 작업자를 식별할 수 있다. 평가된 위험에 따라 보호 동작에는 속도 감소, 경로 변경 또는 정지가 포함될 수 있다. 사람 감지(Human Detection)의 신뢰성은 가림 현상(Occlusion), 낮은 가시성(Poor Visibility) 및 복잡한 산업 현장 배경 조건에서 평가되어야 한다.

보호 이격 거리(Protective Separation Distance)는 사람과 로봇의 상대적인 움직임(Relative Movement)을 고려해야 한다. 사람의 보행 속도(Human Walking Speed), 로봇 속도, 센싱 지연 시간(Sensing Latency) 및 정지 성능은 필요한 이격 거리에 영향을 미칠 수 있다. 감지 불확실성(Detection Uncertainty)이나 예측하기 어려운 사람의 행동으로 위험이 증가하는 경우 추가적인 안전 여유 거리(Safety Margin)가 필요할 수 있다. 특정 환경에서 산출한 이격 거리는 운용 조건과 보호 능력을 평가하지 않고 다른 환경에 그대로 적용할 수 없다.

지형 기반 안전 구역(Terrain-Based Safety Zones)은 보행 안정성(Locomotion Stability)이 저하될 수 있는 장소를 관리한다. 대표적인 예로는 급경사면, 미끄러운 표면, 느슨한 지반, 좁은 가장자리 및 불연속적인 지지 영역(Discontinuous Support Areas)이 있다. 지형 분류(Terrain Classification)는 이동 제한을 결정하는 데 활용할 수 있지만 분류 불확실성(Classification Uncertainty)을 고려해야 한다. 로봇은 보행 및 복구 시스템의 검증된 한계 내에서 안정성을 입증할 수 없는 영역에 진입하지 않아야 한다.

추락 방지 구역(Fall-Prevention Zones)은 계단 가장자리, 고소 작업대, 배수로 및 개방된 굴착 구역 주변에서 특히 중요하다. 로봇의 차체 크기(Body Dimensions), 다리 도달 범위(Leg Reach), 지지 다각형(Support Polygon) 및 가능한 복구 움직임(Recovery Movements)은 필요한 진입 금지 경계(Exclusion Boundary)에 영향을 미친다. 위치 추정 불확실성과 센서 사각지대(Sensor Blind Spots)는 필요한 안전 여유를 증가시킬 수 있다. 보호 경계는 안정성을 이미 상실한 이후 추락을 감지하는 방식에만 의존하지 않고 위험한 접근 자체를 방지해야 한다.

산업 장비 안전 구역(Industrial Equipment Zones)은 로봇과 주변 자산을 기계와의 위험한 상호작용으로부터 보호한다. 이동식 컨베이어(Moving Conveyors), 회전 장비(Rotating Equipment), 로봇 매니퓰레이터(Robotic Manipulators) 및 자율주행 차량(Automated Vehicles)은 상호 조정된 접근 제한이 필요할 수 있다. 구역 정의에서는 기계의 운용 상태(Machinery Operating States)와 예상하지 못한 움직임의 가능성을 고려해야 한다. 상호작용이 필요한 경우 통제된 접근 절차(Controlled Access Procedures)와 검증된 보호 기능이 로봇의 진입과 이탈을 관리해야 한다.

환경 위험 구역(Environmental Hazard Zones)은 과도한 열, 전기적 위험, 유해 화학물질 또는 잠재적인 폭발성 분위기(Potentially Explosive Atmospheres) 주변에서의 운용을 제한할 수 있다. 이러한 제한은 로봇의 환경 등급(Environmental Ratings), 보호 설계(Protective Design) 및 적용 가능한 현장 요구사항에 따라 결정된다. 지리적 접근 제한(Geographic Exclusion)만으로 위험 환경에 대한 적합성이 입증되는 것은 아니다. 엔지니어는 전체 로봇 시스템이 의도된 환경에 적합하게 설계되었으며 운용 승인을 받았는지 평가해야 한다.

디지털 안전 구역(Digital Safety Zones)은 내비게이션 지도(Navigation Maps)와 임무 계획 시스템(Mission Planning Systems)에 통합할 수 있다. 지오펜싱(Geofencing) 메커니즘은 정의된 경계를 넘어서는 계획된 이동을 제한하며, 의미론적 지도(Semantic Maps)는 위치와 운용 제약 조건을 연결한다. 그러나 일반적인 내비게이션 지오펜스를 자동으로 안전 등급 보호 기능(Safety-Rated Protective Function)으로 취급해서는 안 된다. 안전 관련 경계 적용에는 주장하는 위험 감소 수준에 적합한 아키텍처와 검증 방법이 필요하다.

위치 추정 불확실성(Localization Uncertainty)은 안전 구역 적용에 상당한 영향을 미칠 수 있다. 동시적 위치 추정 및 지도 작성(Simultaneous Localization and Mapping, SLAM), 오도메트리(Odometry), 위성항법시스템(Global Navigation Satellite System, GNSS) 또는 지도 정렬(Map Alignment)의 오류는 로봇이 제한 경계까지의 거리를 잘못 판단하게 만들 수 있다. 안전 여유 거리(Safety Margins)는 실제 발생 가능한 위치 및 방향 오차를 고려해야 한다. 위치 추정 신뢰도(Localization Confidence)가 설정된 임계값 이하로 떨어지면 로봇은 속도를 줄이거나 정지하거나 제한 운용 모드(Restricted Operating Mode)로 전환해야 할 수 있다.

구역 전환(Zone Transitions)에는 인지(Perception), 내비게이션(Navigation) 및 안전 관련 제어(Safety-Related Control) 사이의 협조된 동작이 필요하다. 로봇이 주의 구역 경계에 접근하면 보호 개입 구역에 도달하기 전에 운용 한계(Operating Limits)가 변경될 수 있다. 전환 과정에서는 보행을 불안정하게 만드는 급격한 명령을 피해야 한다. 또한 위험 요소가 사라진 후 제한사항을 어떻게 해제할 것인지 정의하여 제어되지 않은 가속이나 성급한 이동 재개를 방지해야 한다.

다중 로봇 운용(Multi-Robot Operations)에서는 여러 이동 플랫폼 사이의 상호작용에 따라 안전 구역이 결정된다. 복도, 점검 경로 또는 충전 구역을 공유하는 로봇은 상호 조정된 교통 관리(Traffic Management)와 이격 규칙(Separation Rules)이 필요할 수 있다. 군집 관리 수준의 일정 조정(Fleet-Level Scheduling)은 충돌 가능성을 줄일 수 있지만 통신이나 협조 기능이 실패하는 경우에도 로컬 보호 메커니즘(Local Protective Mechanisms)은 필요하다. 공유된 안전 가정은 예상되는 로봇 밀도(Robot Density)와 운용 환경에 대해 검증되어야 한다.

안전 구역 감시(Safety Zone Monitoring)는 경계 적용에 사용되는 센싱 및 제어 기능의 무결성(Integrity)과 가용성(Availability)에 의존한다. 센서 오염, 통신 지연, 처리 오류 또는 잘못된 설정은 보호 동작을 손상시킬 수 있다. 진단 메커니즘(Diagnostic Mechanisms)은 관련 고장을 감지하고 적절한 대체 대응(Fallback Responses)을 시작해야 한다. 이중화 센싱(Redundant Sensing)은 견고성(Robustness)을 향상시킬 수 있지만 공통 원인 고장(Common-Cause Failures)과 공유된 환경적 한계도 고려해야 한다.

안전 구역의 검증 및 유효성 확인(Verification and Validation)은 대표적인 운용 조건에서 시험을 수행해야 한다. 엔지니어는 경계 감지 정확도(Boundary Detection Accuracy), 보호 응답 시간(Protective Response Timing), 정지 거리 및 센서나 위치 추정 성능이 저하된 상황에서의 동작을 평가해야 한다. 시험에는 다양한 보행 방식(Gaits), 탑재 하중(Payloads), 지면 조건(Surfaces) 및 제한 구역으로 접근하는 상황이 포함되어야 한다. 검증 증거는 구현된 보호 조치가 명시된 위험 감소 목표를 충족한다는 사실을 입증해야 한다.

안전 구역은 시설, 임무 및 로봇 구성이 변화함에 따라 전체 운용 수명주기(Operational Lifecycle)에 걸쳐 유지관리되어야 한다. 새로운 장비, 임시 건설 작업, 변경된 보행자 이동 경로 또는 업데이트된 소프트웨어는 기존 경계를 더 이상 유효하지 않게 만들 수 있다. 구성 관리(Configuration Management), 정기 점검(Periodic Inspection) 및 현장 사고 분석(Field Incident Analysis)은 지속적인 효과를 유지하는 데 기여한다. 성숙한 안전 구역 아키텍처(Mature Safety Zone Architecture)는 공간적 제한(Spatial Restrictions), 동적 위험 인식(Dynamic Risk Awareness), 신뢰할 수 있는 보호 제어(Dependable Protective Control) 및 추적 가능한 검증 증거(Traceable Validation Evidence)를 통합한다.

## 08.05 Fall Prevention

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

추락 방지(Fall Prevention)는 고소 작업대(Elevated Platforms), 계단(Stairways), 산업 구조물(Industrial Structures) 및 불규칙한 지형(Uneven Terrain) 주변에서 운용되는 사족보행 점검 로봇(Quadruped Inspection Robots)의 기본적인 안전 요구사항이다. 바퀴형 로봇(Wheeled Robots)과 달리 사족보행 시스템은 변화하는 다리 접촉 조건을 통해 차체 하중을 지속적으로 재분배한다. 이러한 동적 동작(Dynamic Behavior)은 높은 이동성을 제공하지만 복잡한 안정성 위험(Stability Risks)을 발생시킨다. 효과적인 추락 방지를 위해서는 기계 설계(Mechanical Design), 지형 인지(Terrain Perception), 보행 제어(Locomotion Control) 및 보호 안전 기능(Protective Safety Functions)을 통합해야 한다.

추락 방지의 주요 목표는 로봇이 안정적인 지지 상태(Stable Support)를 유지할 수 없는 조건에 진입하지 않도록 예방하는 것이다. 추락은 로봇 손상, 점검 장비 파손, 운용 중단 또는 주변 작업자의 부상을 초래할 수 있다. 산업 환경에서는 추락한 로봇이 핵심 기계 설비에 충돌하거나 2차 위험(Secondary Hazards)을 발생시킬 수도 있다. 따라서 추락 방지는 불안정성이 발생할 가능성뿐 아니라 제어되지 않은 움직임(Uncontrolled Movement)의 잠재적인 결과도 고려해야 한다.

추락 위험(Fall Hazards)은 로봇 동역학(Robot Dynamics), 지형 형상(Terrain Geometry), 표면 특성(Surface Properties) 및 환경적 외란(Environmental Disturbances) 사이의 상호작용에서 발생한다. 대표적인 상황에는 보호되지 않은 가장자리 접근, 불안정한 표면으로의 발 디딤, 경사면에서의 접지력 상실 및 예상하지 못한 틈새와의 접촉이 포함된다. 기계적 고장, 액추에이터 결함 및 잘못된 인지 결과는 위험을 더욱 증가시킬 수 있다. 위험 요소 식별(Hazard Identification)에서는 개별 고장뿐 아니라 불안정성을 유발할 수 있는 복합적인 조건도 고려해야 한다.

로봇 안정성(Robot Stability)은 무게중심(Center of Mass), 지지 접촉점(Support Contacts) 및 외력(External Forces) 사이의 관계에 따라 결정된다. 정적 조건(Static Conditions)에서는 무게중심의 투영 위치(Projected Center of Mass)가 지지 안정성을 판단하는 유용한 지표를 제공한다. 그러나 동적 보행(Dynamic Locomotion)에서는 관성력(Inertial Forces)과 변화하는 접촉 조건으로 인해 더욱 포괄적인 분석이 필요하다. 추락 방지 시스템은 정적인 지지 다각형(Static Support Polygon)에만 의존하지 않고 동적 안정성 여유(Dynamic Stability Margins)를 평가해야 한다.

지형 인지(Terrain Perception)는 안정적인 보행이 어려워질 수 있는 위치를 식별하는 데 필수적인 정보를 제공한다. 깊이 카메라(Depth Cameras), 라이다(LiDAR), 스테레오 비전(Stereo Vision) 및 고유수용감각 센서(Proprioceptive Sensors)는 지면 형상과 접촉 조건을 추정할 수 있다. 이러한 측정값은 계단, 가장자리, 구멍 및 불규칙한 표면의 감지를 지원한다. 인지 신뢰성(Perception Reliability)은 낮은 조도, 반사성 재료, 먼지, 비 및 환경 이해 능력을 저하시킬 수 있는 기타 조건에서 평가되어야 한다.

가장자리 감지(Edge Detection)는 로봇이 고소 구조물이나 개방된 굴착 구역(Open Excavations) 주변에서 운용될 때 특히 중요하다. 경계를 감지하지 못하면 로봇의 발이 지지되지 않는 공간으로 진입할 수 있으며, 잘못된 경계 추정은 위험한 차체 위치를 유발할 수 있다. 감지 시스템은 센서 시야각(Sensor Field of View), 측정 불확실성(Measurement Uncertainty) 및 로봇 발과 차체의 기하학적 형상을 고려해야 한다. 추락의 결과가 심각한 경우에는 보수적인 진입 금지 여유 거리(Conservative Exclusion Margins)가 필요하다.

추락 방지 안전 구역(Fall-Prevention Safety Zones)은 지지력 상실(Loss of Support)이 발생할 수 있는 위치 주변에 경계를 설정한다. 이러한 구역에는 계단 가장자리, 배수로(Drainage Channels), 적재 작업대(Loading Platforms) 및 좁은 보행로(Narrow Walkways)가 포함될 수 있다. 구역의 크기는 로봇 폭, 다리 도달 범위(Leg Reach), 정지 거리(Stopping Distance), 위치 추정 불확실성(Localization Uncertainty) 및 가능한 복구 움직임(Recovery Movements)을 고려해야 한다. 안전 경계는 복구 가능성이 낮아지는 자세에 도달하기 전에 위험한 접근을 방지해야 한다.

보행 계획(Locomotion Planning)은 충분한 지지력을 유지할 수 있는 발 디딤 위치(Footholds)와 차체 이동 궤적(Body Trajectories)을 선택함으로써 추락 방지에 기여한다. 발걸음 계획기(Footstep Planners)는 지형 형상, 도달 가능한 접촉 위치 및 예상 안정성을 평가한다. 전신 제어기(Whole-Body Controllers)는 관절 움직임을 조정하여 차체 방향과 접촉력을 제어한다. 계획 알고리즘은 더 짧거나 빠른 점검 경로를 제공하더라도 검증된 안정성 한계(Validated Stability Limits)를 위반하는 움직임을 거부해야 한다.

미끄러짐 방지(Slip Prevention)는 접지력 부족(Insufficient Traction)이 사족보행 로봇을 빠르게 불안정하게 만들 수 있기 때문에 추락 방지와 밀접하게 관련된다. 젖은 바닥, 느슨한 자갈, 기름 오염 및 경사진 표면은 사용 가능한 마찰력(Available Friction)을 감소시킬 수 있다. 접촉력 추정(Contact Force Estimation)과 미끄러짐 감지(Slip Detection)는 접지 조건이 악화되는 상황을 식별하는 데 도움이 된다. 미끄러짐 위험이 증가하면 제어기는 속도를 줄이거나, 보행 매개변수(Gait Parameters)를 변경하거나, 접촉력을 재분배하거나, 대체 경로를 선택할 수 있다.

계단 주행(Stair Traversal)은 지지 접촉점이 서로 다른 높이에 위치하고 로봇이 일시적으로 제한된 수의 발 디딤 지점에 의존할 수 있기 때문에 고유한 위험을 발생시킨다. 잘못된 계단 높이 추정(Step-Height Estimation), 발 배치 오류(Foot Placement Errors) 또는 액추에이터 포화(Actuator Saturation)는 균형 상실을 초래할 수 있다. 안전한 계단 오르기(Stair Climbing)를 위해서는 검증된 기하학적 한계, 제어된 차체 자세 및 충분한 토크 능력이 필요하다. 계단 내려가기(Stair Descending)에서는 전방 운동량(Forward Momentum)과 제어된 하중 이동(Controlled Weight Transfer)에 특히 주의해야 한다.

경사면 주행(Slope Navigation)에서는 중력 하중(Gravitational Loading), 표면 마찰(Surface Friction) 및 로봇 무게중심 위치를 고려해야 한다. 경사각(Slope Angle)이 증가하면 사용 가능한 안정성 여유가 감소하고 필요한 액추에이터 힘이 증가할 수 있다. 로봇은 탑재 하중과 지형 조건에 대해 검증된 경사 한계(Validated Slope Limits) 내에서 운용되어야 한다. 추정된 접지력이나 안정성이 부족해지면 시스템은 추가적인 상승 또는 하강을 피하고 적절한 보호 대응(Protective Response)을 시작해야 한다.

탑재물 구성(Payload Configuration)은 로봇의 질량 분포(Mass Distribution)와 회전 관성(Rotational Inertia)을 변화시켜 추락 위험에 상당한 영향을 미칠 수 있다. 점검 카메라, 열화상 센서(Thermal Sensors), 라이다 및 추가 컴퓨팅 하드웨어는 무게중심을 높이거나 비대칭 하중(Asymmetric Loading)을 발생시킬 수 있다. 이러한 변화는 균형 제어(Balance Control), 정지 동작 및 복구 능력(Recovery Capability)에 영향을 미친다. 승인된 모든 탑재물 구성은 로봇의 안정성 운용 범위(Stability Envelope)와 기계적 운용 한계(Mechanical Operating Limits)를 기준으로 평가해야 한다.

액추에이터 성능(Actuator Performance)은 관절 토크 한계(Joint Torque Limitations)와 제어 지연(Control Delays)이 자세 유지 능력을 감소시킬 수 있기 때문에 또 다른 핵심 요소이다. 모터 과열(Motor Overheating), 엔코더 고장(Encoder Faults), 통신 중단 및 전력 제한(Power Limitations)은 로봇이 필요한 지지력을 생성하지 못하게 할 수 있다. 진단 기능(Diagnostic Functions)은 관련 이상 상태가 제어되지 않은 움직임을 발생시키기 전에 감지해야 한다. 보호 전략(Protective Strategies)은 액추에이터가 명령된 복구 움직임을 수행하지 못할 가능성도 고려해야 한다.

실시간 안정성 감시(Real-Time Stability Monitoring)는 로봇이 허용 가능한 동적 운용 조건(Dynamic Operating Conditions) 내에 있는지 평가한다. 측정 항목에는 차체 기울기(Body Inclination), 각속도(Angular Velocity), 관절 상태(Joint States), 추정 접촉력(Estimated Contact Forces) 및 발과 지면의 상호작용(Foot-Ground Interaction)이 포함될 수 있다. 감시 알고리즘은 균형이 악화되는 경향을 식별할 수 있다. 그러나 감지 임계값(Detection Thresholds)은 정상적인 동적 움직임과 실제로 위험한 불안정성을 구분하고 과도하거나 지연된 개입을 방지하도록 검증되어야 한다.

복구 제어(Recovery Control)는 외란을 완전히 방지할 수 없는 경우 추가적인 보호 능력을 제공한다. 로봇은 자세를 조정하거나, 발 위치를 변경하거나, 제어된 발걸음 대응(Controlled Stepping Response)을 수행하여 균형을 회복할 수 있다. 복구 효과(Recovery Effectiveness)는 사용 가능한 접촉 표면, 액추에이터 능력 및 남아 있는 안정성 여유에 따라 달라진다. 노출된 가장자리나 위험한 기계 주변에서는 대표적인 시험 없이 복구 동작의 신뢰성을 가정해서는 안 된다.

추락 위험에 대한 비상 대응(Emergency Responses)은 즉각적인 액추에이터 차단(Actuator Shutdown)이 붕괴 가능성을 증가시킬 수 있기 때문에 신중한 검토가 필요하다. 지형과 기계적 구성에 따라 제어된 웅크림(Controlled Crouching), 안정화(Stabilization) 또는 움직임 억제(Motion Inhibition)가 토크 제거보다 안전할 수 있다. 일부 고장 조건에서는 어떠한 능동적 복구(Active Recovery)도 불가능할 수 있다. 적절한 대응은 위험성 평가(Risk Assessment)를 통해 정의하고 특정 운용 환경에 대해 검증해야 한다.

인공지능(Artificial Intelligence)은 지형 분류(Terrain Classification), 주행 가능성 추정(Traversability Estimation) 및 불안정한 조건의 예측을 통해 추락 방지를 지원할 수 있다. 학습된 모델(Learned Models)은 고정된 기하학적 규칙으로 표현하기 어려운 복잡한 지형 패턴을 인식할 수 있다. 그러나 잘못된 분류와 데이터 분포 변화(Distribution Shifts)는 위험한 의사결정을 초래할 수 있다. 안전 필수 이동 제약 조건(Safety-Critical Movement Constraints)은 인공지능 예측에만 의존하지 않고 검증된 한계와 보호 메커니즘에 의해 관리되어야 한다.

시뮬레이션(Simulation)과 디지털 트윈 환경(Digital Twin Environments)은 실제 현장 배치 이전에 추락 방지 전략을 평가하기 위한 유용한 도구를 제공한다. 엔지니어는 마찰력, 경사각, 장애물 형상, 탑재물 질량 분포 및 액추에이터 동작의 변화를 분석할 수 있다. 시뮬레이션된 고장(Simulated Failures)은 취약한 보행 상태를 식별하고 보호 대응을 개선하는 데 도움이 된다. 그러나 접촉 동역학(Contact Dynamics)과 지형 특성(Terrain Properties)을 완벽하게 재현하기 어렵기 때문에 시뮬레이션 결과는 실제 측정값과의 상관관계 검증(Correlation)을 거쳐야 한다.

추락 방지 유효성 확인(Fall-Prevention Validation)에는 가장자리, 계단, 경사면, 미끄러운 표면 및 예상하지 못한 외란을 포함하는 대표적인 시험이 필요하다. 엔지니어는 통제된 조건에서 안정성 여유(Stability Margins), 감지 정확도(Detection Accuracy), 응답 시간(Response Timing), 정지 성능(Stopping Performance) 및 복구 성공률(Recovery Success)을 측정해야 한다. 시험에서는 센서 성능 저하와 관련 액추에이터 고장도 평가해야 한다. 위험한 실험에는 적절한 구속 장치(Restraints), 통제된 시험 시설(Controlled Facilities) 및 작업자와 장비를 보호하는 절차가 적용되어야 한다.

성숙한 추락 방지 아키텍처(Mature Fall-Prevention Architecture)는 지형 인식(Terrain Awareness), 보수적인 안전 경계(Conservative Safety Boundaries), 검증된 보행 한계(Validated Locomotion Limits), 지속적인 안정성 감시(Continuous Stability Monitoring) 및 위험 감소형 보호 대응(Risk-Reducing Protective Responses)을 통합한다. 그 효과는 기계적 능력(Mechanical Capabilities), 센서 신뢰도(Sensor Confidence), 제어 권한(Control Authority) 및 환경 조건(Environmental Conditions) 사이의 일관성을 유지하는 데 달려 있다. 따라서 추락 방지는 시험, 운용 피드백, 유지보수 및 체계적인 안전 재평가(Systematic Safety Reassessment)를 통해 지속적으로 발전시켜야 하는 엔지니어링 책임이다.

## 08.06 Emergency Stop

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

비상 정지(Emergency Stopping)는 예상하지 못한 움직임이 작업자, 장비 또는 기반 시설에 위험을 초래할 수 있는 산업 환경에서 운용되는 사족보행 점검 로봇(Quadruped Inspection Robots)의 기본적인 보호 기능(Protective Function)이다. 고정형 기계와 달리 사족보행 로봇은 자세와 균형을 유지하기 위해 지속적인 액추에이터 힘(Actuator Forces)에 의존한다. 따라서 비상 정지 설계(Emergency-Stop Design)는 위험한 움직임을 중단하는 것뿐 아니라 로봇을 지지하는 힘을 제거했을 때 발생하는 결과까지 고려해야 한다.

비상 정지 기능(Emergency-Stop Function)의 주요 목적은 의도적인 보호 개입(Protective Intervention)을 통해 임박했거나 이미 발생한 위험을 방지하거나 감소시키는 것이다. 이 기능은 운용자와 기타 승인된 작업자가 위험 상황에 대응할 수 있는 수단을 제공한다. 비상 정지는 본질적으로 안전한 설계(Inherently Safe Design), 자동 보호 기능(Automatic Protective Functions) 또는 로봇 개발 과정에서 수립된 체계적인 위험 감소 조치(Systematic Risk Reduction Measures)를 대체하는 것이 아니라 이를 보완하는 보호 수단(Complementary Protective Measure)이다.

비상 정지 요구사항(Emergency-Stop Requirements)은 위험 요소 식별(Hazard Identification)과 위험성 평가(Risk Assessment)에서 도출된다. 엔지니어는 충돌, 제어되지 않은 보행(Uncontrolled Locomotion), 액추에이터 오작동(Actuator Malfunctions), 예상하지 못한 사람의 접근 및 산업 장비와의 위험한 상호작용을 검토해야 한다. 각 시나리오에서는 적절한 정지 동작(Stopping Behavior)과 그 결과를 평가해야 한다. 선택된 대응은 불안정성, 제어되지 않은 붕괴(Uncontrolled Collapse) 또는 예상하지 못한 에너지 방출(Unexpected Energy Release)을 통해 추가적인 위험을 발생시키지 않으면서 전체 위험을 감소시켜야 한다.

비상 정지 아키텍처(Emergency-Stop Architecture)는 일반적으로 작동 장치(Initiation Device), 안전 관련 제어 로직(Safety-Related Control Logic), 통신 인터페이스(Communication Interfaces) 및 최종 제어 요소(Final Control Elements)로 구성된다. 작동 장치는 정지 요구 신호(Stop Demand)를 생성하고, 안전 관련 제어기(Safety-Related Controller)는 요청을 처리하여 필요한 보호 동작을 명령한다. 모터 드라이브(Motor Drives), 브레이크(Brakes) 또는 전원 차단 장치(Power Isolation Devices)는 해당 대응을 실행한다. 전체 제어 체인은 고장 발생 시 동작(Fault Behavior), 응답 시간(Response Time) 및 신뢰성(Reliability)을 기준으로 평가되어야 한다.

비상 정지 장치(Emergency-Stop Devices)는 작동이 필요한 작업자가 쉽게 식별하고 접근하며 이해할 수 있어야 한다. 물리적 비상 정지 작동기(Physical Emergency-Stop Actuators)는 일반적으로 적용 가능한 기계 안전 관행에 따라 노란색 배경(Yellow Background)에 빨간색 조작 요소(Red Operating Element)를 사용한다. 설치 위치는 로봇의 움직임, 운용자의 접근성 및 예측 가능한 비상 상황을 고려해야 한다. 작업자가 로봇에 안전하게 접근할 수 없는 경우 추가적인 원격 작동 방식(Remote Activation Methods)이 적절할 수 있다.

원격 비상 정지(Remote Emergency Stopping)는 신중한 엔지니어링 검토가 필요한 통신 의존성(Communication Dependencies)을 발생시킨다. 무선 명령 손실(Wireless Command Loss), 네트워크 혼잡(Network Congestion), 과도한 지연 시간(Excessive Latency) 또는 수신기 오작동(Receiver Malfunction)은 원격 정지 요청이 로봇에 도달하지 못하게 할 수 있다. 따라서 안전 관련 원격 정지에는 적절하게 설계된 통신 감시(Communication Supervision)와 고장 대응(Fault Responses)이 필요하다. 일반 무선 네트워크를 통해 전송되는 통상적인 애플리케이션 명령(Application Command)을 검증된 비상 정지 기능으로 자동 간주해서는 안 된다.

사족보행 로봇은 기계적 안정성(Mechanical Stability)이 협조된 관절 토크(Coordinated Joint Torque)에 의존하기 때문에 정지 동작에 특별한 주의가 필요하다. 즉각적인 모터 차단(Immediate Motor Shutdown)은 차체를 지지하는 데 필요한 힘을 제거하여 로봇이 쓰러지거나 미끄러지게 할 수 있다. 이러한 결과는 계단, 경사면, 고소 작업대 또는 작업자 주변에서 특히 위험하다. 따라서 비상 정지 전략(Emergency-Stop Strategies)은 기계적 능력(Mechanical Capabilities), 환경적 위험(Environmental Hazards) 및 검증된 정지 성능(Validated Stopping Performance)에 따라 선택되어야 한다.

제어 정지(Controlled Stopping)는 감속 중 균형을 유지하는 것이 위험을 감소시키는 경우 적절한 대응이 될 수 있다. 제어기는 명령 속도(Commanded Velocity)를 감소시키고, 다리 배치(Leg Placement)를 조정하며, 안정적인 자세(Stable Posture)로 전환할 수 있다. 그러나 이러한 전략은 정상적으로 작동하는 센서, 연산 장치 및 액추에이터에 의존한다. 엔지니어는 비상 정지 기능이 요구되는 고장 및 위험 조건에서도 이러한 구성 요소의 신뢰성이 충분히 유지되는지 평가해야 한다.

정지 범주(Stopping Categories)는 비상 정지 요구에 대한 다양한 대응 방식을 구분하는 유용한 체계를 제공한다. IEC 60204-1은 범주 0(Category 0)을 관련 액추에이터의 전원을 즉시 제거하는 정지 방식으로, 범주 1(Category 1)을 제어 정지 후 전원을 제거하는 방식으로 설명한다. 범주 2(Category 2)는 제어 정지 이후에도 전원을 유지하지만 ISO 13850에 따른 비상 정지 범주에는 해당하지 않는다. 정지 범주의 선택은 로봇의 위험 요소와 적용 요구사항을 반영해야 한다.

비상 정지(Emergency Stopping)와 보호 정지(Protective Stopping)의 차이를 이해하는 것은 중요하다. 비상 정지는 실제로 발생했거나 임박한 비상 상황에 대응하기 위해 시작되며, 일반적으로 사람의 의도적인 조작을 통해 작동한다. 보호 정지는 안전 관련 감시(Safety-Related Monitoring)가 위험 조건을 감지했을 때 자동으로 시작될 수 있다. 두 기능 모두 액추에이터 동작에 영향을 미칠 수 있지만 작동 조건(Triggering Mechanisms), 요구사항, 재설정 절차(Reset Procedures) 및 의도된 목적은 별도로 정의되어야 한다.

비상 정지 작동(Emergency-Stop Activation)은 일반적인 임무 명령(Mission Commands)과 자율 내비게이션 요청(Autonomous Navigation Requests)보다 우선순위가 높아야 한다. 점검 애플리케이션, 인공지능 계획기(AI Planners) 및 원격 운용자(Remote Operators)는 활성화된 비상 정지 요구를 무효화할 수 없어야 한다. 안전 관련 제어 로직은 지정된 재설정 조건이 충족될 때까지 필요한 정지 상태(Stop Condition)를 유지해야 한다. 소프트웨어 아키텍처(Software Architecture)는 일반 명령 처리 과정에서 위험한 움직임이 의도치 않게 복구되는 것을 방지해야 한다.

재설정 동작(Reset Behavior)은 비상 정지 설계의 핵심 요소이다. 비상 정지 작동기를 해제하거나 재설정하는 행위가 로봇의 움직임을 자동으로 재시작해서는 안 된다. 재시작(Restart)은 위험 조건이 해결된 이후 별도의 의도적인 조작을 통해 이루어져야 한다. 사족보행 로봇의 경우 복구 절차(Recovery Procedure)에는 움직임을 허용하기 전에 차체 자세(Body Posture), 액추에이터 준비 상태(Actuator Readiness), 주변 환경의 안전 확보(Environmental Clearance) 및 충분한 지지 안정성(Support Stability)을 확인하는 과정도 필요할 수 있다.

액추에이터 및 드라이브 인터페이스(Actuator and Drive Interfaces)는 비상 정지 대응을 예측 가능한 방식으로 실행해야 한다. 안전 관련 기능(Safety-Related Functions)에는 토크 제거(Torque Removal), 제어 감속(Controlled Deceleration), 제동(Braking) 또는 기타 검증된 메커니즘이 포함될 수 있다. 안전 토크 차단(Safe Torque Off, STO)은 드라이브가 모터 토크를 생성하지 못하도록 할 수 있지만 로봇의 자세를 본질적으로 유지하거나 기계적 제동(Mechanical Braking)을 제공하지는 않는다. 엔지니어는 그 결과가 추가적인 위험을 발생시키는지, 보조 지지 메커니즘(Supplementary Support Mechanisms)이 필요한지 평가해야 한다.

고소 구조물(Elevated Structures) 주변에서의 비상 정지는 제어되지 않은 붕괴가 로봇 손상을 넘어서는 결과를 초래할 수 있기 때문에 추가적인 예방 조치가 필요하다. 작업대 가장자리 근처에서 운용되는 로봇은 지지 토크(Supporting Torque)가 사라지거나 정지 요구 이후에도 운동량(Momentum)이 지속되면 추락할 수 있다. 따라서 위험성 평가에서는 정지 궤적(Stopping Trajectories), 지지 형상(Support Geometry), 잔여 움직임(Residual Movement) 및 잠재적인 2차 충돌(Secondary Impacts)을 검토해야 한다. 진입 금지 구역(Exclusion Zones)과 물리적 보호 장치(Physical Safeguards)가 필요할 수 있다.

전원 시스템 동작(Power-System Behavior)은 비상 정지의 효과에 영향을 미칠 수 있다. 배터리 고장(Battery Faults), 전력 분배 장애(Power Distribution Failures) 및 갑작스러운 전압 손실(Sudden Voltage Loss)은 제어 정지 절차의 실행을 방해할 수 있다. 전력이 공급되는 안정화 기능(Powered Stabilization)에 의존하는 설계에서는 예측 가능한 고장 상황에서의 에너지 가용성(Energy Availability)을 평가해야 한다. 기계식 브레이크(Mechanical Brakes), 수동 지지 구조(Passive Support Features) 또는 기타 보호 수단은 특정 위험을 줄일 수 있지만 의도된 운용 조건에서 효과가 입증되어야 한다.

기능 안전 엔지니어링(Functional Safety Engineering)은 안전 관련 비상 정지 제어 기능에 대한 신뢰성 요구사항(Reliability Requirements)을 수립한다. ISO 13850, IEC 60204-1 및 관련 기능 안전 체계(Functional Safety Frameworks)를 포함한 적용 가능한 표준은 설계와 평가에 대한 지침을 제공한다. 필요한 성능 수준(Performance Level) 또는 안전 무결성 수준(Integrity Level)은 해당되는 경우 위험성 평가를 통해 도출되어야 한다. 비상 정지 버튼(Emergency-Stop Button)이 존재한다는 사실만으로 표준 적합성(Compliance)이나 충분한 시스템 수준의 안전성(System-Level Safety)이 입증되는 것은 아니다.

비상 정지 응답 시간(Emergency-Stop Response Time)은 전체 보호 제어 체인(Protective Chain)에 걸쳐 측정되어야 한다. 여기에는 작동기 활성화(Actuator Activation), 신호 전송(Signal Transmission), 안전 로직 처리(Safety Logic Processing), 드라이브 응답(Drive Response) 및 정의된 정지 상태에 도달하는 데 필요한 실제 물리적 움직임(Physical Motion)이 포함된다. 전체 응답 시간은 로봇 속도, 보행 방식(Gait), 탑재 하중(Payload) 및 지형에 따라 달라질 수 있다. 유효성 확인(Validation)은 정지 성능이 위험성 평가를 통해 설정된 보호 거리(Protective Distances)와 운용 한계(Operating Limits)에 부합하는지 확인해야 한다.

내결함성(Fault Tolerance)과 진단 기능(Diagnostics)은 필요할 때 비상 정지 기능을 사용할 수 있도록 보장하는 데 도움이 된다. 엔지니어는 배선 단선(Broken Wiring), 접점 고착(Stuck Contacts), 프로세서 고장(Processor Faults), 통신 장애(Communication Failures) 및 드라이브 인터페이스 이상(Drive-Interface Abnormalities)을 검토해야 한다. 진단 메커니즘(Diagnostic Mechanisms)은 성공적인 정지를 방해할 수 있는 고장을 감지할 수 있다. 안전 아키텍처에서 요구하는 경우 적절한 채널 이중화(Channel Redundancy)와 감시 기능(Monitoring)은 개별 구성 요소에 대한 의존성을 줄이고 위험한 고장을 드러낼 수 있다.

비상 정지 시험(Emergency-Stop Testing)은 정상 보행(Normal Locomotion), 회전(Turning), 계단 주행(Stair Traversal), 경사면 운용(Slope Operation) 및 대표적인 탑재물 구성(Payload Configurations)을 포함해야 한다. 시험에서는 정지 거리, 차체 안정성(Body Stability), 액추에이터 동작 및 복구 절차를 평가해야 한다. 고장 주입 시험(Fault Injection Tests)과 통신 중단 시험(Communication Interruption Tests)은 보호 제어 체인의 취약점을 드러낼 수 있다. 위험한 시험은 적절한 구속 장치(Restraints)와 작업자 보호 조치를 갖춘 통제된 시험 시설(Controlled Facilities)에서 수행되어야 한다.

운용 절차(Operational Procedures)는 누가 비상 정지를 작동할 수 있는지, 위험 조건을 어떻게 보고하는지, 언제 재시작이 허용되는지를 정의해야 한다. 운용자는 로봇이 이미 불안정한 상태라면 비상 정지가 추락을 방지하지 못할 수도 있다는 점을 이해해야 한다. 교육 훈련(Training)에는 물리적 및 원격 작동 방식, 정지 후 점검(Post-Stop Inspection) 및 안전한 복구(Safe Recovery)가 포함되어야 한다. 유지보수 활동(Maintenance Activities)에서도 비상 정지 장치와 관련 제어 인터페이스의 지속적인 기능을 확인해야 한다.

성숙한 비상 정지 아키텍처(Mature Emergency-Stop Architecture)는 접근하기 쉬운 작동 메커니즘(Accessible Initiation Mechanisms), 신뢰할 수 있는 안전 관련 제어(Dependable Safety-Related Control), 검증된 정지 동작(Validated Stopping Behavior) 및 통제된 재시작 절차(Controlled Restart Procedures)를 통합한다. 그 효과는 액추에이터 에너지(Actuator Energy), 차체 안정성(Body Stability), 지형(Terrain) 및 사람의 위험 노출(Human Exposure) 사이의 관계를 이해하는 데 달려 있다. 사족보행 점검 로봇에서 비상 정지는 단순히 모터를 비활성화하는 명령이 아니라 완전한 위험 감소 기능(Risk-Reduction Function)으로 설계되어야 한다.

## 08.07 Human Robot Interaction

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

인간-로봇 상호작용(Human-Robot Interaction)은 작업자, 기술자 및 방문객과 공간을 공유하는 환경에서 운용되는 사족보행 점검 로봇(Quadruped Inspection Robots)의 핵심적인 안전 고려사항이다. 고정형 산업 기계와 달리 사족보행 로봇은 변화하는 공간을 자율적으로 이동하며 예상하지 못한 방향에서 사람에게 접근할 수 있다. 안전한 상호작용(Safe Interaction)을 위해서는 사람의 행동과 운용 불확실성(Operational Uncertainty)을 고려하는 인지(Perception), 동작 제어(Motion Control), 통신(Communication) 및 보호 기능(Protective Functions)의 협조가 필요하다.

인간-로봇 상호작용 안전(Human-Robot Interaction Safety)의 주요 목적은 사람과 로봇 시스템 사이의 효과적인 협력을 지원하면서 부상과 위험 상황을 예방하는 것이다. 상호작용에는 직접 감독(Direct Supervision), 원격 운용(Remote Operation), 유지보수(Maintenance) 또는 자율 점검 중 우발적인 마주침(Incidental Encounters)이 포함될 수 있다. 각 상황은 서로 다른 위험 노출 조건(Exposure Conditions)을 발생시킨다. 안전 엔지니어링(Safety Engineering)은 예측 가능한 사람의 행동, 로봇의 한계 및 예상하지 못한 움직임의 결과를 고려해야 한다.

인간-로봇 상호작용은 운용 환경(Operational Environment)을 이해하고 사람이 로봇과 마주칠 수 있는 위치를 식별하는 것에서 시작된다. 산업용 복도, 생산 현장, 계단 및 장비실은 서로 다른 이동 제약 조건(Movement Constraints)과 가시성 조건(Visibility Conditions)을 가진다. 위험성 평가(Risk Assessment)에서는 보행자 이동량(Pedestrian Traffic), 접근 제한 구역(Restricted Access Areas) 및 잠재적인 대피 경로(Escape Routes)를 검토해야 한다. 그 결과로 도출된 요구사항은 허용 가능한 접근 거리, 운용 속도 및 보호 대응(Protective Responses)을 결정한다.

사람 감지(Human Detection)는 로봇이 운용 공간에 진입하는 사람을 인식해야 하므로 안전한 상호작용의 필수 구성 요소이다. RGB 카메라(RGB Cameras), 깊이 센서(Depth Sensors), 라이다(LiDAR) 및 기타 센싱 기술은 보행자 식별(Pedestrian Identification)과 추적(Tracking)을 지원할 수 있다. 그러나 낮은 조도, 가림 현상(Occlusion), 반사성 표면(Reflective Surfaces) 또는 센서 오염(Sensor Contamination)에서는 감지 성능이 저하될 수 있다. 안전 관련 감지 기능(Safety-Related Detection Functions)에는 적절한 신뢰성 평가(Reliability Assessment)와 유효성 확인(Validation)이 필요하다.

사람 추적(Human Tracking)은 로봇이 보행자의 위치, 이동 방향 및 계획된 이동 궤적(Planned Trajectories)과의 잠재적인 충돌 가능성을 추정하도록 한다. 예측 알고리즘(Prediction Algorithms)은 사람이 로봇의 이동 경로를 가로지르거나 점검 위치에 접근할 가능성을 예상할 수 있다. 이러한 예측은 내비게이션 효율성(Navigation Efficiency)을 향상시키고 불필요한 정지를 줄일 수 있다. 그러나 사람의 움직임에는 본질적인 불확실성이 있으므로 보호 의사결정(Protective Decisions)에는 보수적인 가정과 검증된 이격 여유 거리(Validated Separation Margins)를 반영해야 한다.

보호 이격(Protective Separation)은 안전한 인간-로봇 상호작용의 핵심 원칙이다. 로봇은 상대적인 움직임(Relative Movement), 센싱 지연 시간(Sensing Latency), 제어 응답(Control Response) 및 정지 능력(Stopping Capability)을 고려한 거리를 유지해야 한다. 이격 요구사항(Separation Requirements)은 로봇 속도, 탑재 하중(Payload), 보행 방식(Gait) 및 환경 조건에 따라 달라질 수 있다. 불규칙한 지형에서 빠르게 이동하는 사족보행 로봇은 안정적인 자세로 정지해 있는 로봇보다 더 큰 보호 이격 거리(Protective Distance)가 필요할 수 있다.

속도 관리(Speed Management)는 상호작용 위험을 감소시키는 추가적인 수단을 제공한다. 로봇은 혼잡한 복도, 유지보수 작업자 주변 또는 지정된 주의 구역(Caution Zones)에서 낮은 속도로 운용될 수 있다. 속도 제한(Speed Limits)은 정지 성능과 접촉으로 인해 발생할 수 있는 잠재적인 결과를 반영해야 한다. 동적 속도 적응(Dynamic Speed Adaptation)은 운용 유연성(Operational Flexibility)을 향상시킬 수 있지만 일반적인 내비게이션이나 인공지능 계획 기능이 실패하더라도 안전 관련 제한(Safety-Related Limits)은 계속 적용될 수 있어야 한다.

충돌 회피(Collision Avoidance)는 환경 인지(Environmental Perception)와 동작 계획(Motion Planning)을 통합하여 위험한 마주침을 방지한다. 내비게이션 시스템은 보행자가 예정된 경로를 가로막는 경우 경로를 변경하거나 속도를 줄이거나 정지할 수 있다. 사족보행 로봇은 측면 차체 움직임(Lateral Body Movement), 다리 스윙 궤적(Leg Swing Trajectories) 및 자세 변화(Posture Changes)도 고려해야 한다. 로봇 차체에 충분한 여유 공간(Clearance)을 제공하는 경로라도 움직이는 다리나 장착된 점검 장비로 인해 주변 작업자를 위험에 노출시킬 수 있다.

물리적 접촉 위험(Physical Contact Hazards)은 일반적인 차량 충돌을 넘어서는 다양한 위험을 포함한다. 사족보행 로봇에는 관절형 조인트(Articulated Joints), 이동 링크 구조(Moving Linkages) 및 강력한 액추에이터(Powerful Actuators)가 포함되어 충격(Impact), 압착(Crushing) 또는 끼임 위험(Trapping Hazards)을 발생시킬 수 있다. 예상하지 못한 웅크림(Crouching), 회전(Turning) 또는 균형 복구(Balance Recovery)는 로봇이 차지하는 공간을 변화시킬 수 있다. 기계 설계(Mechanical Design)는 접근 가능한 끼임 지점(Pinch Points)을 최소화해야 하며, 운용 절차와 보호 제어(Protective Controls)는 이동 중 위험한 접촉을 제한해야 한다.

로봇의 동작은 주변 작업자가 이해할 수 있고 합리적으로 예측 가능해야 한다. 갑작스러운 가속(Sudden Acceleration), 예상하지 못한 방향 전환(Unexpected Direction Changes) 및 이유를 알 수 없는 정지는 혼란을 일으키거나 위험한 반응을 유발할 수 있다. 동작 계획(Motion Planning)은 가능한 경우 제어된 전환(Controlled Transitions)과 명확한 이동 의도(Movement Intentions)를 우선해야 한다. 예측 가능한 동작(Predictable Behavior)이 보호 기능의 필요성을 없애지는 않지만 불확실성을 줄이고 공유 산업 환경에서 더욱 안전한 공존(Safe Coexistence)을 지원할 수 있다.

통신 인터페이스(Communication Interfaces)는 사람이 로봇의 운용 상태(Operating State)와 의도된 동작(Intended Actions)을 이해하도록 돕는다. 시각적 표시기(Visual Indicators), 청각적 경고(Audible Alerts) 및 운용자 디스플레이(Operator Displays)는 이동 시작, 점검 활동, 접근 제한 또는 감지된 고장을 전달할 수 있다. 경고 방식(Warning Methods)은 소음이 크거나 시각적으로 복잡한 환경에서도 명확하게 구분될 수 있어야 한다. 이러한 인터페이스는 상황 인식(Situational Awareness)을 향상시키지만 필요한 물리적 또는 기능적 보호 장치(Physical or Functional Safeguards)를 대체하는 수단으로 취급해서는 안 된다.

운용자 인터페이스(Operator Interfaces)는 불필요한 정보로 작업자에게 부담을 주지 않으면서 안전한 감독(Safe Supervision)을 지원해야 한다. 원격 제어 스테이션(Remote Control Stations)은 로봇 위치, 카메라 영상(Camera Feeds), 임무 상태(Mission Status) 및 안전 관련 경고(Safety-Related Warnings)를 표시할 수 있다. 중요한 정보는 적시에 의사결정(Timely Decisions)을 내릴 수 있도록 충분히 명확하게 제시되어야 한다. 인터페이스 설계(Interface Design)는 통신 지연(Communication Delay), 불완전한 상황 인식(Incomplete Situational Awareness) 및 운용자가 로봇 주변 환경을 잘못 해석할 가능성을 고려해야 한다.

수동 개입(Manual Intervention)은 운용자가 자율 로봇의 제어권을 인수할 때 추가적인 위험을 발생시킨다. 자율 모드(Autonomous Mode)와 원격 조작 모드(Teleoperated Mode) 사이의 전환은 정의된 승인 절차(Authorization Procedures)와 전환 절차(Transition Procedures)를 따라야 한다. 제어 권한(Control Ownership)은 명확하게 유지되어 여러 명령 출처(Command Sources)에서 충돌하는 명령이 발생하지 않도록 해야 한다. 사람 주변에서 수동 운용이 허용되는 경우에도 적절한 속도 제한, 보호 감시(Protective Monitoring) 및 비상 정지 기능(Emergency-Stop Capabilities)이 계속 사용 가능해야 한다.

유지보수 상호작용(Maintenance Interaction)은 기술자가 로봇이 정지한 상태에서 관절, 센서, 배터리 및 기계 부품에 접근할 수 있기 때문에 특별한 주의가 필요하다. 외관상 정지한 상태라고 해서 저장 에너지(Stored Energy)가 없거나 예상하지 못한 액추에이터 움직임이 발생하지 않는다는 보장은 없다. 유지보수 절차(Maintenance Procedures)는 안전한 격리(Safe Isolation), 안정화(Stabilization) 및 확인 단계(Verification Steps)를 정의해야 한다. 위험 에너지(Hazardous Energy)가 존재하는 경우 적절한 잠금 조치(Lockout)와 에너지 제어 절차(Energy-Control Practices)가 필요하다.

인적 요인(Human Factors)은 모든 상호작용 보호 조치(Interaction Safeguards)의 효과에 영향을 미친다. 운용자는 주의가 분산되거나 로봇의 능력을 과소평가하거나 자율 시스템이 항상 자신의 존재를 인식할 것이라고 가정할 수 있다. 로봇에 대한 익숙함은 특히 반복적인 점검 임무(Inspection Missions) 중 위험한 근접 행동을 유발할 수 있다. 교육 훈련(Training)은 개인의 주의력에만 의존하지 않으면서 로봇의 한계, 경고 신호(Warning Signals), 접근 제한 구역(Restricted Zones) 및 비정상 동작(Abnormal Behavior)에 대한 올바른 대응 방법을 설명해야 한다.

취약하거나 로봇에 익숙하지 않은 작업자와의 상호작용에는 추가적인 고려가 필요하다. 방문객(Visitors), 임시 작업자(Temporary Workers) 및 로봇 시스템에 익숙하지 않은 사람은 이동 의도나 안전 경계(Safety Boundaries)를 인식하지 못할 수 있다. 현장별 절차(Site-Specific Procedures)는 접근 승인(Access Authorization), 감독(Supervision) 및 경고 전달(Warning Communication)을 다루어야 한다. 사람이 로봇의 동작을 합리적으로 이해할 것으로 기대하기 어려운 경우에는 물리적 분리(Physical Separation) 또는 추가적인 보호 제한(Protective Restrictions)이 필요할 수 있다.

인공지능(Artificial Intelligence)은 활동 인식(Activity Recognition), 의도 추정(Intention Estimation) 및 상황 인식 기반 내비게이션(Context-Aware Navigation)을 통해 인간-로봇 상호작용을 향상시킬 수 있다. 시각언어모델(Vision-Language Models)은 음성 명령(Verbal Instructions)을 해석하거나 관측된 상황을 운용자에게 설명할 수 있다. 그러나 인공지능이 생성한 해석은 부정확하거나 모호할 수 있다. 안전 필수 이동 허가(Safety-Critical Movement Permissions)와 보호 정지 결정(Protective Stopping Decisions)은 학습된 예측에만 의존하지 않고 검증된 메커니즘(Validated Mechanisms)에 의해 제한되어야 한다.

다중 로봇 환경(Multi-Robot Environments)은 사람이 여러 대의 이동 로봇을 동시에 마주칠 수 있기 때문에 상호작용 측면에서 추가적인 과제를 발생시킨다. 군집 조정(Fleet Coordination)은 교통 흐름(Traffic Flow), 공유 복도(Shared Corridors) 및 점검 구역 접근을 관리할 수 있다. 그러나 통신이 실패하거나 보행자가 예상하지 못한 행동을 하는 경우 협조된 계획(Coordinated Planning)만으로 로컬 안전(Local Safety)이 보장되지는 않는다. 각 로봇은 중앙 집중식 일정 관리(Centralized Scheduling)와 임무 최적화(Mission Optimization)에 독립적인 적절한 보호 능력(Protective Capabilities)을 유지해야 한다.

인간-로봇 상호작용 유효성 확인(Human-Robot Interaction Validation)에는 대표적인 보행자 마주침(Pedestrian Encounters), 횡단 움직임(Crossing Movements), 가림 상황(Occlusion Scenarios) 및 예상하지 못한 접근 상황이 포함되어야 한다. 엔지니어는 관련 운용 조건에서 감지 성능(Detection Performance), 이격 거리(Separation Distance), 응답 시간(Response Time) 및 정지 동작(Stopping Behavior)을 측정해야 한다. 시험에서는 통신 장애(Communication Failures), 운용자 오류(Operator Errors) 및 모드 전환(Mode Transitions)도 검토해야 한다. 통제된 시험(Controlled Trials)과 문서화된 합격 기준(Documented Acceptance Criteria)은 상호작용 위험이 충분히 감소되었다는 증거를 제공한다.

성숙한 인간-로봇 상호작용 아키텍처(Mature Human-Robot Interaction Architecture)는 신뢰할 수 있는 인지(Dependable Perception), 보호 이격(Protective Separation), 예측 가능한 움직임(Predictable Movement), 이해하기 쉬운 의사소통(Understandable Communication) 및 명확하게 정의된 운용 책임(Operational Responsibilities)을 통합한다. 그 효과는 사람이 완벽하게 예측 가능한 장애물처럼 행동하지 않는다는 사실을 인식하는 데 달려 있다. 따라서 안전한 상호작용은 엔지니어링 제어(Engineering Controls), 인간 중심 절차(Human-Centered Procedures), 지속적인 유효성 확인(Continuous Validation) 및 현장 경험(Field Experience)에 기반한 체계적인 개선(Systematic Improvement)을 통해 유지되어야 한다.

## 08.08 Field Safety

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

현장 안전(Field Safety)은 산업 플랜트(Industrial Plants), 건설 현장(Construction Sites), 에너지 시설(Energy Facilities), 터널(Tunnels) 및 실외 기반 시설(Outdoor Infrastructure)에 배치되는 사족보행 점검 로봇(Quadruped Inspection Robots)의 기본적인 요구사항이다. 통제된 실험실 환경과 달리 실제 현장에는 변화하는 지형(Changing Terrain), 예측하기 어려운 사람의 활동(Unpredictable Human Activity) 및 운용 위험 요소(Operational Hazards)가 존재한다. 안전한 배치(Safe Deployment)를 위해서는 로봇의 능력, 현장 조건, 작업자의 책임 및 기존 산업 안전 절차(Industrial Safety Procedures) 사이의 체계적인 조정이 필요하다.

현장 안전 엔지니어링(Field Safety Engineering)의 주요 목적은 로봇 점검 활동(Robotic Inspection Activities)이 작업자, 장비 또는 주변 기반 시설에 허용할 수 없는 위험(Unacceptable Risks)을 발생시키지 않도록 보장하는 것이다. 로봇은 실험실 조건에서 정상적으로 작동하더라도 실제 현장 배치 중 예상하지 못한 위험에 직면할 수 있다. 따라서 환경 변동성(Environmental Variability), 불완전한 지도(Incomplete Maps), 제한된 가시성(Restricted Visibility) 및 장비 간 상호작용(Equipment Interactions)은 운용 시작 전에 평가하고 각 임무 전반에 걸쳐 지속적으로 감시해야 한다.

현장별 위험성 평가(Site-Specific Risk Assessment)는 안전한 현장 배치의 기반을 형성한다. 엔지니어는 이동 기계(Moving Machinery), 고소 구조물(Elevated Structures), 전기 설비(Electrical Installations), 화학 공정(Chemical Processes) 및 제한된 작업 공간(Restricted Workspaces)과 관련된 위험 요소를 식별해야 한다. 각 위험 요소에 대해서는 노출 가능성(Exposure Probability), 잠재적 심각도(Potential Severity) 및 적용 가능한 보호 조치(Protective Measures)를 고려해야 한다. 이러한 평가는 로봇의 운용 한계(Operating Limitations)와 발생 가능한 고장의 결과를 모두 다루어야 한다.

현장 배치 계획(Field Deployment Planning)은 지형, 접근 경로, 장애물 및 운용 제한사항을 문서화하는 체계적인 현장 조사(Site Survey)에서 시작된다. 조사에서는 계단, 경사면, 배수로(Drainage Channels), 좁은 통로(Narrow Passages) 및 로봇 복구(Recovery)가 어려울 수 있는 위치를 식별해야 한다. 기존 시설 도면(Facility Drawings)과 디지털 지도(Digital Maps)는 계획 수립을 지원할 수 있지만 현재 상태를 정확하게 반영하지 못할 수 있다. 중요한 이동 경로(Critical Routes)는 자율 운용(Autonomous Operation) 전에 직접 점검을 통해 확인해야 한다.

환경 조건(Environmental Conditions)은 사족보행 이동성(Quadruped Mobility)과 점검 신뢰성(Inspection Reliability)에 상당한 영향을 미칠 수 있다. 비, 눈, 먼지, 진흙, 극한 온도(Temperature Extremes) 및 낮은 조도(Poor Illumination)는 센서, 액추에이터 및 접지력(Traction)에 영향을 줄 수 있다. 현장 안전 요구사항(Field Safety Requirements)은 허용 가능한 운용 조건(Acceptable Operating Conditions)과 임무 중단(Mission Suspension)이 필요한 상황을 정의해야 한다. 환경적 운용 한계(Environmental Limits)는 구성 요소의 명목 사양(Nominal Component Specifications)에 대한 가정이 아니라 검증된 장비 성능(Verified Equipment Capabilities)을 반영해야 한다.

지형 안전(Terrain Safety)은 임무 수행 중 지면 조건이 변화할 수 있으므로 지속적인 평가가 필요하다. 느슨한 자갈(Loose Gravel), 젖은 콘크리트(Wet Concrete), 불안정한 잔해(Unstable Debris) 및 손상된 바닥(Damaged Flooring)은 발 디딤 신뢰성(Foothold Reliability)을 감소시킬 수 있다. 인지 시스템(Perception Systems)은 위험한 표면을 식별해야 하며, 보행 제어기(Locomotion Controllers)는 적절한 안정성 여유(Stability Margins)를 유지해야 한다. 지형 불확실성(Terrain Uncertainty)이 검증된 한계를 초과하면 로봇은 감속하거나 대체 경로를 선택하거나 정의된 보호 상태(Protective State)로 전환해야 한다.

산업 시설(Industrial Facilities)에는 로봇과 독립적으로 움직일 수 있는 기계와 관련된 위험 요소가 존재한다. 컨베이어(Conveyors), 크레인(Cranes), 지게차(Forklifts), 자동문(Automated Doors) 및 이동 장비(Mobile Equipment)는 예상하지 못한 충돌 상황을 발생시킬 수 있다. 배치 계획에서는 시설 운용자(Facility Operators)와의 협조 절차(Coordination Procedures)를 수립하고 운용 제한 구역(Restricted Operating Areas)을 정의해야 한다. 검증된 협조 메커니즘(Verified Coordination Mechanism)이 존재하지 않는 한 로봇 내비게이션(Robot Navigation)은 다른 기계가 로봇을 인식하거나 양보할 것이라고 가정해서는 안 된다.

전기 안전(Electrical Safety)은 변전소(Substations), 개폐 장치(Switchgear), 배전 장비(Power Distribution Equipment) 및 통전 상태의 산업 설비(Energized Industrial Installations) 주변에서 특히 중요하다. 로봇은 노출된 도체(Exposed Conductors), 전자기 간섭(Electromagnetic Interference) 또는 접근 거리 제한 구역(Restricted Clearance Zones)에 직면할 수 있다. 점검 절차(Inspection Procedures)는 허용 접근 거리(Permitted Approach Distances)와 장비별 접근 요구사항(Equipment-Specific Access Requirements)을 정의해야 한다. 원격 운용 로봇(Remotely Operated Robot)을 사용한다고 해서 전기적 위험이 제거되거나 기존의 격리 및 승인 절차(Isolation and Authorization Procedures)가 대체되는 것은 아니다.

화학 물질 및 위험 물질 환경(Chemical and Hazardous-Material Environments)에서는 로봇의 움직임이나 장비 고장이 점화(Ignition), 오염(Contamination) 또는 유해 물질 노출(Exposure Risks)을 유발할 수 있으므로 추가적인 고려가 필요하다. 인화성 대기(Flammable Atmospheres), 부식성 물질(Corrosive Substances) 및 독성 가스(Toxic Gases)는 전기 장비와 기계적 운용에 제한을 부과할 수 있다. 이러한 환경을 대상으로 하는 로봇에는 적절한 장비 적합성 평가(Equipment Suitability Assessments)와 적용 가능한 보호 조치(Protection Measures)가 필요하다. 일반 상용 로봇(Standard Commercial Robots)이 폭발 위험 대기(Explosive Atmospheres)에 적합하다고 가정해서는 안 된다.

사람의 안전(Human Safety)은 현장 운용(Field Operations)에서 여전히 핵심적인 고려사항이다. 작업자는 예상하지 못하게 로봇 이동 경로에 진입하거나 점검 장비에 접근하거나 정지한 로봇을 도우려고 시도할 수 있다. 안전 운용 절차(Safe Operating Procedures)는 보행자 이격(Pedestrian Separation), 경고 전달(Warning Communication) 및 접근 제한(Access Restrictions)을 수립해야 한다. 운용자는 자율 장애물 회피(Autonomous Obstacle Avoidance)가 특히 센서 성능 저하(Sensor Degradation)나 통신 장애(Communication Failure) 상황에서 발생할 수 있는 모든 인간-로봇 상호작용(Human-Robot Interaction)에 대한 보호를 보장하지는 않는다는 점을 이해해야 한다.

통신 신뢰성(Communication Reliability)은 넓거나 장애물이 많은 시설에서 운용되는 로봇을 감독하는 능력에 영향을 미친다. 무선 신호(Wireless Signals)는 금속 구조물(Metal Structures), 지하 통로(Underground Passages), 전자기 간섭(Electromagnetic Interference) 또는 거리로 인해 약해질 수 있다. 임무 계획(Mission Planning)에서는 통신 가능 범위의 한계(Coverage Limitations)를 식별하고 연결 손실(Connection Loss)에 대한 적절한 대응을 정의해야 한다. 안전 관련 정지(Safety-Related Stopping) 또는 보호 동작(Protective Behavior)은 원격 운용자와의 중단 없는 통신에만 의존해서는 안 된다.

위치 추정 및 내비게이션 장애(Localization and Navigation Failures)는 로봇이 접근 제한 구역이나 고소 구조물 주변에서 운용될 때 심각한 현장 위험을 발생시킬 수 있다. 실내에서는 위성항법시스템(GNSS) 신호를 사용할 수 없을 수 있으며, 반복적인 구조가 나타나는 환경에서는 시각 기반 또는 라이다 기반 위치 추정(Visual or LiDAR Localization)의 성능이 저하될 수 있다. 위치 불확실성(Position Uncertainty)은 이동 허가(Navigation Permissions)와 보호 경계(Protective Boundaries)에 반영되어야 한다. 위치 추정 신뢰도(Localization Confidence)가 검증된 운용 요구사항보다 낮아지면 로봇은 위험한 위치를 향해 계속 이동하지 않아야 한다.

배터리 및 전원 시스템 안전(Battery and Power-System Safety)은 현장 배치, 충전, 운송 및 복구 전반에 걸쳐 고려되어야 한다. 배터리 손상(Battery Damage), 과열(Overheating), 수분 침투(Moisture Ingress) 및 커넥터 고장(Connector Failures)은 전기적 또는 열적 위험(Electrical or Thermal Hazards)을 발생시킬 수 있다. 충전 장소(Charging Locations)는 적절한 환경 조건, 장비 보호 및 감독 절차(Supervision Procedures)를 제공해야 한다. 현장 작업자는 비정상적인 배터리 동작(Abnormal Battery Behavior)을 인식하고 기존의 격리 및 비상 대응 요구사항(Isolation and Emergency-Response Requirements)을 따르도록 교육받아야 한다.

점검 탑재 장비(Inspection Payloads)는 보행 이동(Locomotion)과 관련된 위험 외에도 추가적인 위험을 발생시킬 수 있다. 열화상 카메라(Thermal Cameras), 가스 센서(Gas Sensors), 음향 계측 장비(Acoustic Instruments), 로봇 매니퓰레이터(Robotic Manipulators) 및 특수 측정 장비(Specialized Measurement Equipment)는 로봇의 균형을 변화시키거나 추가적인 운용 제한을 발생시킬 수 있다. 탑재 장비 장착(Payload Mounting)과 케이블 배선(Cable Routing)은 현장 배치 전에 검증되어야 한다. 승인된 모든 구성은 검증된 기계적, 전기적 및 환경적 운용 한계(Mechanical, Electrical, and Environmental Operating Limits) 내에서 유지되어야 한다.

비상 대비(Emergency Preparedness)는 현장 사고가 유지보수 작업자나 통제된 복구 시설에서 멀리 떨어진 위치에서 발생할 수 있기 때문에 필수적이다. 절차에는 로봇 추락(Robot Falls), 이동 불능(Immobilization), 예상하지 못한 움직임(Unexpected Movement), 배터리 고장(Battery Faults) 및 통신 손실(Loss of Communication)에 대한 대응이 포함되어야 한다. 복구 작업(Recovery Operations)은 불안정하거나 통전 상태의 장비에 접근하는 작업자의 안전을 고려해야 한다. 필요한 경우 비상 정지 작동(Emergency-Stop Activation)이 가능해야 하지만 모든 위험한 결과를 방지할 수 있다고 가정해서는 안 된다.

운용 감독(Operational Supervision)은 임무 감시(Mission Monitoring)와 명확하게 할당된 인적 책임(Human Responsibilities)을 결합해야 한다. 감독자는 원격 인터페이스(Remote Interfaces)를 통해 로봇 상태(Robot Status), 센서 건전성(Sensor Health), 경로 진행 상태(Route Progress) 및 감지된 이상(Detected Anomalies)을 확인할 수 있다. 상황 확대 대응 절차(Escalation Procedures)는 운용자가 언제 임무를 일시 정지하거나 종료하거나 수동 개입(Manual Intervention)을 수행해야 하는지 명시해야 한다. 자율 운용(Autonomous Operation)은 특히 환경 조건이 로봇의 검증된 능력(Validated Capabilities)을 벗어나는 경우 책임 있는 감독(Accountable Oversight)의 필요성을 없애지 않는다.

현장 유지보수(Field Maintenance)는 기술자가 통제되지 않은 환경에서 로봇을 점검하거나 수리할 때 위험을 발생시킨다. 개입하기 전에 로봇을 안정화하고 적용 가능한 절차에 따라 위험 에너지원(Hazardous Energy Sources)을 제어해야 한다. 손상된 관절(Damaged Joints), 고온 액추에이터(Hot Actuators), 불안정한 지형(Unstable Terrain) 및 오염된 부품(Contaminated Components)은 추가적인 위험을 발생시킬 수 있다. 유지보수 활동은 가능한 경우 지정된 안전 구역(Designated Safe Areas)에서 적절한 공구(Tools), 보호 장비(Protective Equipment) 및 작업 승인(Authorization)을 갖추고 수행되어야 한다.

현장 안전 유효성 확인(Field Safety Validation)은 실험실 시험에만 의존하지 않고 대표적인 운용 조건(Representative Operational Conditions)에서 허용 가능한 동작을 입증해야 한다. 시험에는 지형 변화(Terrain Variation), 환경 노출(Environmental Exposure), 보행자와의 마주침(Pedestrian Encounters), 통신 중단(Communication Interruptions) 및 관련 구성 요소 고장(Component Failures)이 포함되어야 한다. 성능 측정(Performance Measurements)에는 안정성(Stability), 정지 동작(Stopping Behavior), 위치 추정 신뢰성(Localization Reliability) 및 보호 대응 효과(Protective Response Effectiveness)가 포함되어야 한다. 합격 기준(Acceptance Criteria)은 현장 배치 승인(Deployment Approval) 전에 수립되어야 한다.

운용 기록(Operational Records)은 지속적인 현장 안전 개선(Continuous Field Safety Improvement)을 위한 필수적인 근거를 제공한다. 임무 로그(Mission Logs), 고장 보고서(Fault Reports), 환경 측정값(Environmental Measurements) 및 사고 조사(Incident Investigations)는 초기 설계에서 예상하지 못한 조건을 드러낼 수 있다. 아차 사고(Near Misses)는 보호 조치의 취약점을 나타낼 수 있으므로 실제 고장과 함께 분석해야 한다. 하드웨어, 소프트웨어, 탑재 장비 또는 현장 조건의 변경은 이전에 허용된 위험(Previously Accepted Risks)에 대한 적절한 재평가(Reassessment)를 유발해야 한다.

성숙한 현장 안전 아키텍처(Mature Field Safety Architecture)는 현장 평가(Site Assessment), 검증된 운용 한계(Validated Operating Limits), 보호 제어(Protective Control), 교육받은 작업자(Trained Personnel), 비상 대비(Emergency Preparedness) 및 지속적인 운용 피드백(Continuous Operational Feedback)을 통합한다. 그 효과는 로봇의 기술적 능력(Technical Capabilities)과 실제 산업 환경(Industrial Environments)의 조건 사이에서 일관성을 유지하는 데 달려 있다. 따라서 현장 안전은 초기 배치 계획부터 운용, 유지보수, 개조(Modification) 및 최종 폐기(Eventual Retirement)에 이르기까지 지속되는 생애주기 전반의 책임(Lifecycle Responsibility)으로 다루어져야 한다.

## 08.09 Cybersecurity Safety

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

사이버보안 안전(Cybersecurity Safety)은 연결된 산업 환경(Connected Industrial Environments)에서 운용되는 사족보행 점검 로봇(Quadruped Inspection Robots)의 기본적인 요구사항이다. 이러한 로봇은 무선 통신(Wireless Communication), 임베디드 제어기(Embedded Controllers), 센서(Sensors), 자율 내비게이션(Autonomous Navigation) 및 원격 관리 서비스(Remote Management Services)를 통합한다. 따라서 사이버보안 장애(Cybersecurity Failure)는 물리적 움직임, 점검 정확도 및 작업자 안전에 영향을 미칠 수 있다. 안전한 운용을 위해서는 디지털 자산(Digital Assets), 제어 기능(Control Functions) 및 로봇의 의사결정이 영향을 미치는 물리적 공정(Physical Processes)을 통합적으로 보호해야 한다.

사이버보안(Cybersecurity)과 기능 안전(Functional Safety)은 서로 다르지만 점점 더 밀접하게 연결되는 엔지니어링 문제를 다룬다. 사이버보안은 무단 접근(Unauthorized Access), 조작(Manipulation) 및 서비스 중단(Disruption)으로부터 시스템을 보호하며, 기능 안전은 위험한 시스템 동작(Hazardous System Behavior)으로 인해 발생하는 위험을 감소시킨다. 침해된 로봇 제어기(Compromised Robot Controller)는 위험한 이동 명령을 내리거나 보호 감시(Protective Monitoring)를 비활성화할 수 있다. 따라서 물리적 안전에 영향을 미칠 수 있는 사이버보안 위협은 시스템 수준 위험 분석(System-Level Hazard Analysis)과 위험 관리(Risk Management)에 포함되어야 한다.

사이버보안 위협 모델(Cybersecurity Threat Model)은 자산(Assets), 통신 경로(Communication Pathways), 신뢰 경계(Trust Boundaries) 및 잠재적 공격자(Potential Attackers)를 식별해야 한다. 관련 자산에는 동작 제어기(Motion Controllers), 내비게이션 컴퓨터(Navigation Computers), 안전 인터페이스(Safety Interfaces), 펌웨어(Firmware), 점검 데이터(Inspection Data) 및 운용자 인증 정보(Operator Credentials)가 포함된다. 위협은 침해된 네트워크(Compromised Networks), 악성 소프트웨어(Malicious Software), 승인되지 않은 장치(Unauthorized Devices) 또는 노출된 유지보수 인터페이스(Exposed Maintenance Interfaces)에서 발생할 수 있다. 평가에서는 보안 침해가 위험한 로봇 동작으로 이어질 수 있는 시나리오를 우선적으로 다루어야 한다.

네트워크 아키텍처(Network Architecture)는 사이버보안 안전의 핵심 요소이다. 사족보행 로봇은 운용자 스테이션(Operator Stations), 군집 관리 서버(Fleet Servers), 클라우드 플랫폼(Cloud Platforms) 및 산업 제어 시스템(Industrial Control Systems)과 통신할 수 있다. 네트워크 분리(Network Segmentation)는 안전 관련 구성 요소와 범용 네트워크(General-Purpose Networks) 사이의 불필요한 통신을 제한할 수 있다. 방화벽(Firewalls), 접근 정책(Access Policies) 및 감시 게이트웨이(Monitored Gateways)는 공격 노출을 줄이는 데 도움이 된다. 네트워크 설계는 비핵심 서비스(Noncritical Services)의 침해가 위험한 움직임에 대한 직접적인 제어 권한으로 이어지지 않도록 해야 한다.

인증(Authentication)은 사용자, 장치 및 소프트웨어 서비스가 로봇 기능에 접근할 권한이 있는지 확인한다. 강력한 신원 관리(Strong Identity Management)는 운용자(Operators), 유지보수 기술자(Maintenance Technicians), 관리자(Administrators) 및 자동화 애플리케이션(Automated Applications)을 구분해야 한다. 역할 기반 접근 제어(Role-Based Access Control)는 동작 제한 변경이나 펌웨어 배포와 같은 민감한 작업을 제한할 수 있다. 인증 메커니즘(Authentication Mechanisms)은 현장 조건에 적합해야 하며, 동시에 공유 인증 정보(Shared Credentials)나 통제되지 않은 권한 상승(Uncontrolled Privilege Escalation)을 방지해야 한다.

보안 통신(Secure Communication)은 로봇과 외부 시스템 사이에서 교환되는 명령과 운용 정보를 보호한다. 암호화(Encryption)와 메시지 인증(Message Authentication)은 도청(Interception), 변조(Modification) 및 명령 위장(Command Impersonation)의 위험을 감소시킬 수 있다. 통신 프로토콜(Communication Protocols)은 재전송 공격(Replay Attacks), 오래된 메시지(Stale Messages) 및 승인되지 않은 명령 주입(Unauthorized Command Injection)에도 대응해야 한다. 보안 메커니즘(Security Mechanisms)은 특히 통신이 시간에 민감한 감독 기능(Time-Sensitive Supervisory Functions)을 지원하는 경우 지연 시간(Latency)과 연산 부하(Computational Overhead)를 기준으로 평가되어야 한다.

원격 운용(Remote Operation)은 외부 명령이 로봇의 물리적 움직임에 영향을 미칠 수 있기 때문에 특별한 사이버보안 위험을 발생시킨다. 원격 조작 인터페이스(Teleoperation Interface)에 대한 무단 접근은 공격자가 로봇을 작업자나 위험한 장비 쪽으로 이동시키도록 허용할 수 있다. 원격 제어 세션(Remote-Control Sessions)에는 인증된 승인(Authenticated Authorization)과 명확하게 정의된 제어 권한(Control Ownership)이 필요하다. 감독 인터페이스(Supervisory Interface)나 원격 운용자 계정(Remote Operator Account)이 침해되더라도 안전 관련 이동 제약 조건(Safety-Related Movement Constraints)은 계속 유효해야 한다.

소프트웨어 무결성(Software Integrity)은 사족보행 로봇이 상호 연결된 여러 컴퓨팅 구성 요소에 의존하기 때문에 필수적이다. 보안 부팅(Secure Boot), 서명된 펌웨어(Signed Firmware) 및 검증된 소프트웨어 패키지(Verified Software Packages)는 승인되지 않은 코드 실행(Unauthorized Code Execution)을 방지하는 데 도움이 될 수 있다. 업데이트(Updates)는 설치 전에 인증되고 검사되어야 한다. 무결성 검증(Integrity Verification)은 동작 제어 소프트웨어(Motion-Control Software), 인지 모듈(Perception Modules) 및 구성 파일(Configuration Files)까지 확대되어야 한다. 침해된 소프트웨어 구성 요소가 안전 필수 기능(Safety-Critical Functions)에 대한 무제한 권한을 자동으로 획득해서는 안 된다.

사이버보안 안전에는 체계적인 취약점 및 패치 관리(Vulnerability and Patch Management)도 필요하다. 운영체제(Operating Systems), 미들웨어(Middleware), 통신 라이브러리(Communication Libraries) 및 인공지능 프레임워크(AI Frameworks)에는 악용 가능한 취약점(Exploitable Weaknesses)이 존재할 수 있다. 제조업체와 운용자는 로봇 생애주기(Robot Lifecycle) 전반에 걸쳐 소프트웨어 목록(Software Inventories)을 유지하고 보안 권고(Security Advisories)를 평가해야 한다. 드라이버(Drivers), 실행 타이밍(Timing) 또는 의존성(Dependencies)의 변경이 물리적 동작을 변화시킬 수 있으므로 업데이트에는 통제된 시험(Controlled Testing)이 필요하다. 긴급 보안 패치(Urgent Security Patches)도 검증된 안전 요구사항(Validated Safety Requirements)을 유지해야 한다.

안전 관련 제어 기능(Safety-Related Control Functions)은 침해된 비안전 소프트웨어(Compromised Non-Safety Software)의 간섭으로부터 보호되어야 한다. 비상 정지(Emergency Stopping), 보호 제한(Protective Limits) 및 액추에이터 동작 억제(Actuator Inhibition)에는 독립적인 하드웨어(Independent Hardware) 또는 적절하게 격리된 안전 관련 제어기(Isolated Safety-Related Controllers)가 필요할 수 있다. 구성 요소가 프로세서, 전원 자원 또는 통신 채널을 공유하는 경우 논리적 분리(Logical Separation)만으로는 충분하지 않을 수 있다. 아키텍처는 예측 가능한 사이버보안 장애가 필수 보호 기능(Required Protective Functions)을 쉽게 우회할 수 없음을 입증해야 한다.

센서 무결성(Sensor Integrity)은 자율 내비게이션(Autonomous Navigation)과 점검 의사결정(Inspection Decisions) 모두에 영향을 미친다. 조작된 카메라 영상(Manipulated Camera Images), 위조된 라이다 측정값(Falsified LiDAR Measurements) 또는 손상된 위치 추정 데이터(Corrupted Localization Data)는 위험한 경로 선택(Unsafe Route Selection)을 유발할 수 있다. 공격자는 노출된 센서 인터페이스(Exposed Sensor Interfaces)나 데이터 처리 파이프라인(Data Processing Pipelines)의 취약점을 악용할 수 있다. 독립적인 측정값의 교차 검증(Cross-Checking Independent Measurements)과 센서 측정 타당성 감시(Sensor Plausibility Monitoring)는 복원력(Resilience)을 향상시킬 수 있다. 그러나 이중화(Redundancy)는 공통 원인 고장(Common-Mode Failures)과 조직적인 데이터 조작(Coordinated Manipulation)을 고려해야 한다.

인공지능(Artificial Intelligence)은 학습 모델(Learned Models)이 데이터, 소프트웨어 라이브러리 및 컴퓨팅 인프라(Computational Infrastructure)에 의존하기 때문에 추가적인 사이버보안 고려사항을 발생시킨다. 모델 변조(Model Tampering), 악의적인 입력(Malicious Inputs) 및 침해된 학습 데이터셋(Compromised Training Datasets)은 인지 또는 계획 동작을 변화시킬 수 있다. 적대적 예제(Adversarial Examples)는 경우에 따라 잘못된 객체 인식(Object Recognition)이나 지형 해석(Terrain Interpretation)을 유발할 수 있다. 따라서 안전 필수 이동 허가(Safety-Critical Movement Permissions)는 인공지능이 생성한 예측에만 의존하지 않고 검증된 보호 메커니즘(Validated Protective Mechanisms)에 의해 제한되어야 한다.

산업 시스템 통합(Industrial Integration)은 로봇이 감독 시스템(Supervisory Systems), 유지보수 플랫폼(Maintenance Platforms) 및 시설 네트워크(Facility Networks)와 정보를 교환할 때 공격 표면(Attack Surface)을 확대한다. 운영 기술(Operational Technology, OT)과의 인터페이스는 침해된 로봇이 연결된 다른 장비로 침투하는 경로가 될 수 있으므로 신중하게 제어해야 한다. 반대로 침해된 시설 네트워크가 로봇 운용에 영향을 미칠 수도 있다. 보안 경계(Security Boundaries)는 불필요한 권한을 제한하고 점검 데이터 교환이 승인되지 않은 제어 동작(Unauthorized Control Actions)을 가능하게 하지 않도록 해야 한다.

물리적 접근 보안(Physical Access Security)도 중요하다. 로봇은 승인되지 않은 사람이 하드웨어에 직접 접근할 수 있는 장소에서 운용되기 때문이다. 노출된 USB 포트(USB Ports), 디버깅 커넥터(Debugging Connectors), 이동식 저장 장치(Removable Storage) 및 유지보수 인터페이스(Maintenance Interfaces)는 시스템 침해의 기회를 제공할 수 있다. 보호 조치에는 통제된 서비스 접근(Controlled Service Access), 변조 흔적 확인 메커니즘(Tamper-Evident Mechanisms) 및 제한된 진단 권한(Restricted Diagnostic Privileges)이 포함될 수 있다. 물리적 보안 정책(Physical Security Policies)은 정상적인 점검, 수리 및 비상 복구 활동과 양립할 수 있어야 한다.

가용성 공격(Availability Attacks)은 통신, 연산 또는 센싱 자원이 고갈될 때 안전 문제로 이어질 수 있다. 서비스 거부 공격(Denial-of-Service Attacks)은 원격 감독(Remote Supervision)을 중단시키거나 내비게이션 업데이트(Navigation Updates)를 지연시키거나 상황 인식(Situational Awareness)을 저하시킬 수 있다. 로봇은 통신 손실(Communication Loss), 프로세서 과부하(Processor Overload) 및 서비스 이용 불가(Unavailable Services)에 대한 보호 대응(Protective Responses)을 정의해야 한다. 적절한 대응은 지형과 안정성에 따라 달라지며, 즉각적인 전원 차단(Immediate Power Removal)이 제어된 안정화(Controlled Stabilization)보다 더 위험할 수 있기 때문이다.

보안 감시(Security Monitoring)는 의심스러운 활동(Suspicious Activity)과 비정상적인 시스템 동작(Abnormal System Behavior)을 조기에 감지하도록 지원한다. 관련 지표에는 반복적인 인증 실패(Authentication Failures), 예상하지 못한 구성 변경(Configuration Changes), 비정상적인 네트워크 트래픽(Unusual Network Traffic) 및 승인되지 않은 소프트웨어 실행(Unauthorized Software Execution)이 포함된다. 감시 시스템은 제한된 온보드 컴퓨팅 자원(Onboard Computing Resources)에 과도한 부담을 주지 않으면서 유용한 증거를 보존해야 한다. 물리적 안전에 영향을 미치는 보안 경고(Security Alerts)에는 명확하게 정의된 상황 확대 대응 절차(Escalation Procedures)와 사이버보안 담당자 및 로봇 운용자 사이의 협조가 필요하다.

사고 대응 계획(Incident Response Planning)은 디지털 침해(Digital Compromise)와 즉각적인 물리적 위험(Immediate Physical Hazards)을 모두 다루어야 한다. 승인되지 않은 제어(Unauthorized Control)가 의심되는 경우 작업자는 로봇의 움직임을 제한하거나 통신 경로(Communication Pathways)를 격리하거나 보호 기능(Protective Functions)을 작동해야 할 수 있다. 대응 절차는 고소 구조물이나 위험한 기계 주변에서 로봇을 불안정하게 만드는 행동을 피해야 한다. 복구(Recovery)에는 사고 조사(Investigation), 무결성 검증(Integrity Verification), 필요한 경우 인증 정보 교체(Credential Replacement) 및 안전한 운용 조건(Safe Operating Conditions)의 확인이 포함되어야 한다.

사이버보안 유효성 확인(Cybersecurity Validation)은 보안 시험(Security Testing)과 물리적 안전 평가(Physical Safety Assessment)를 결합해야 한다. 침투 시험(Penetration Testing), 구성 검토(Configuration Review), 통신 고장 주입(Communication Fault Injection) 및 소프트웨어 무결성 검사(Software Integrity Checks)는 악용 가능한 취약점을 드러낼 수 있다. 시험에서는 침해된 인터페이스가 동작 제한(Motion Limits)을 변경하거나 보호 감시(Protective Monitoring)를 비활성화하거나 안전한 정지(Safe Stopping)를 방해할 수 있는지 검토해야 한다. 잠재적으로 위험한 시험은 적절한 보호 조치(Safeguards)와 문서화된 합격 기준(Documented Acceptance Criteria)을 갖춘 통제된 환경(Controlled Environments)에서 수행되어야 한다.

표준 및 엔지니어링 프레임워크(Standards and Engineering Frameworks)는 산업용 로봇 시스템에 사이버보안을 통합하기 위한 지침을 제공한다. IEC 62443은 산업 자동화 및 제어 시스템 보안(Industrial Automation and Control System Security)을 다루며, ISO 12100은 기계류 위험성 평가 및 위험 감소(Machinery Risk Assessment and Risk Reduction)를 지원한다. 기능 안전 표준(Functional Safety Standards)은 안전 관련 제어 기능(Safety-Related Control Functions)이 포함되는 경우 추가적인 요구사항을 제공한다. 적용 요구사항(Applicable Requirements)은 로봇의 의도된 용도(Intended Use), 통합 환경(Integration Context) 및 규제 환경(Regulatory Environment)에 따라 달라진다.

성숙한 사이버보안 안전 아키텍처(Mature Cybersecurity Safety Architecture)는 보안 개발(Secure Development), 통제된 접근(Controlled Access), 보호된 통신(Protected Communications), 소프트웨어 무결성(Software Integrity), 안전 기능 격리(Safety-Function Isolation), 감시(Monitoring) 및 사고 대응(Incident Response)을 통합한다. 그 효과는 배치, 유지보수, 업데이트 및 폐기 전반에 걸쳐 보안을 유지하는 데 달려 있다. 사족보행 점검 로봇에서 사이버보안은 디지털 침해가 물리적 움직임, 환경과의 상호작용(Environmental Interaction) 및 사람의 위험 노출(Human Exposure)에 직접적인 영향을 미칠 수 있으므로 지속적인 물리적 안전 문제(Physical Safety Concern)로 다루어져야 한다.

## 08.10 Safety Certification

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

안전 인증(Safety Certification)은 사족보행 점검 로봇(Quadruped Inspection Robots)이 산업 현장에 배치되기 전에 적용 가능한 안전 요구사항(Applicable Safety Requirements)을 충족한다는 것을 입증하기 위한 체계적인 기반을 제공한다. 인증 과정에는 위험 요소(Hazards), 보호 기능(Protective Functions), 엔지니어링 증거(Engineering Evidence) 및 관련 표준 준수 여부(Conformity with Relevant Standards)에 대한 평가가 포함된다. 사족보행 로봇은 자율 이동성(Autonomous Mobility), 관절형 기구(Articulated Mechanisms) 및 산업용 점검 장비(Industrial Inspection Equipment)를 결합하므로 기존 기계류의 위험과 동적인 로봇 동작(Dynamic Robotic Behavior)에 따른 위험을 모두 고려해야 한다.

안전 인증의 목적은 로봇이 절대로 고장 나지 않는다는 것을 보장하는 것이 아니라, 정의된 운용 조건(Defined Operating Conditions)에서 식별된 위험이 허용 가능한 수준(Acceptable Level)으로 감소되었음을 입증하는 것이다. 인증 요구사항(Certification Requirements)은 로봇의 의도된 용도(Intended Application), 배치 환경(Deployment Environment) 및 규제 관할권(Regulatory Jurisdiction)에 따라 달라진다. 제조업체는 의무적인 법적 요구사항(Mandatory Legal Obligations)과 자발적 표준(Voluntary Standards), 고객별 요구사항(Customer-Specific Requirements)을 구분해야 한다. 적합성 주장(Compliance Claims)에는 적용 범위와 한계가 명확하게 제시되어야 한다.

안전 인증은 로봇 시스템의 의도된 사용(Intended Use)과 합리적으로 예측 가능한 오용(Reasonably Foreseeable Misuse)을 정의하는 것에서 시작된다. 엔지니어는 운용 환경(Operating Environments), 임무 프로파일(Mission Profiles), 탑재 장비 구성(Payload Configurations) 및 작업자와의 상호작용(Interaction with Personnel)을 문서화해야 한다. 이러한 정의에는 로봇이 자율적으로 운용되는지, 원격 감독(Remote Supervision)을 받는지 또는 직접 원격 조작(Direct Teleoperation)을 통해 운용되는지가 명시되어야 한다. 이러한 조건은 위험 요소 식별(Hazard Identification), 위험성 평가(Risk Assessment) 및 후속 적합성 평가(Conformity Evaluation)의 경계를 설정한다.

기계류 위험성 평가(Machinery Risk Assessment)는 기계적(Mechanical), 전기적(Electrical), 열적(Thermal) 및 운용상 위험(Operational Hazards)을 평가하기 위한 기반을 제공한다. ISO 12100은 위험 요소 식별, 위험 추정(Risk Estimation) 및 위험 감소 조치(Risk-Reduction Measures) 선정에 관한 원칙을 제공한다. 사족보행 로봇의 경우 다리 움직임(Leg Movement), 관절 힘(Joint Forces), 예상하지 못한 보행 이동(Unexpected Locomotion), 추락(Falls) 및 불안정한 자세(Unstable Postures)를 평가에 포함해야 한다. 점검 탑재 장비(Inspection Payloads), 유지보수 활동(Maintenance Activities) 및 환경 조건(Environmental Conditions)과 관련된 위험도 고려해야 한다.

기능 안전 평가(Functional Safety Assessment)는 안전 관련 제어 시스템(Safety-Related Control Systems)이 요구되는 보호 기능을 충분한 신뢰성(Reliability)으로 수행할 수 있는지 검토한다. ISO 13849-1은 성능 수준(Performance Levels)을 이용하여 제어 시스템의 안전 관련 부분(Safety-Related Parts of Control Systems)을 평가하는 프레임워크를 제공한다. IEC 62061은 안전 무결성 요구사항(Safety Integrity Requirements)에 기반한 또 다른 기계류 기능 안전 프레임워크(Machinery Functional Safety Framework)를 제공한다. 표준의 선택과 적용은 제어 아키텍처(Control Architecture), 식별된 위험 요소 및 적용 가능한 규제 요구사항에 따라 결정된다.

안전 기능(Safety Functions)은 성능을 평가하기 전에 명확하게 규정되어야 한다. 대표적인 기능에는 비상 정지(Emergency Stopping), 보호 정지(Protective Stopping), 속도 제한(Speed Limitation), 움직임 억제(Movement Inhibition) 및 위험한 운용 조건 감시(Monitoring of Hazardous Operating Conditions)가 포함될 수 있다. 각 기능에는 정의된 작동 조건(Triggering Condition), 응답 동작(Response Behavior) 및 안전 상태(Safe State)가 필요하다. 사족보행 로봇은 액추에이터 토크(Actuator Torque)를 제거하면 기계적으로 안정된 상태가 되는 대신 로봇이 붕괴하거나 넘어질 수 있다는 점에서 특별한 과제를 가진다.

비상 정지 인증(Emergency-Stop Certification)에서 고려해야 할 사항에는 접근성(Accessibility), 제어 우선순위(Control Priority), 재설정 동작(Reset Behavior) 및 그에 따른 물리적 응답(Physical Response)이 포함된다. ISO 13850은 비상 정지 기능 설계(Emergency-Stop Function Design)에 관한 원칙을 제공하며, IEC 60204-1은 관련 전기 장비 요구사항(Electrical Equipment Requirements)을 다룬다. 비상 정지 기능을 재설정할 때 위험한 움직임이 자동으로 시작되어서는 안 된다. 유효성 확인(Validation)을 통해 선택된 정지 전략(Stopping Strategy)이 대표적인 로봇 자세와 운용 조건에서 위험을 감소시킨다는 것을 입증해야 한다.

전기 안전 평가(Electrical Safety Assessment)는 전력 분배(Power Distribution), 절연(Insulation), 보호 본딩(Protective Bonding), 커넥터(Connectors), 배터리(Batteries) 및 고장 보호(Fault Protection)를 고려한다. 적용 가능한 요구사항은 장비 설계와 의도된 용도에 따라 달라진다. 배터리 구동 사족보행 로봇(Battery-Powered Quadruped Robots)은 충전 인터페이스(Charging Interfaces), 열적 위험(Thermal Hazards), 단락(Short Circuits) 및 손상된 에너지 저장 구성 요소(Damaged Energy-Storage Components)에 특별한 주의를 기울여야 한다. 전기적 적합성 증거(Electrical Compliance Evidence)는 정상 운용(Normal Operation)과 합리적으로 예측 가능한 고장 조건(Foreseeable Fault Conditions)을 모두 포함해야 한다.

전자기 적합성(Electromagnetic Compatibility, EMC)은 전자기 간섭(Interference)이 센서, 통신 및 임베디드 제어 시스템(Embedded Control Systems)에 영향을 미칠 수 있기 때문에 중요하다. 관련 전자기 적합성 요구사항은 지정된 운용 조건에서의 방출(Emissions)과 내성(Immunity)을 다룰 수 있다. 기본적인 전자기 시험(Electromagnetic Tests)을 통과한 로봇이라도 전기적 잡음이 심한 산업 시설(Electrically Noisy Industrial Facilities)에서는 추가적인 평가가 필요할 수 있다. 안전 평가에서는 전자기 간섭이 위험한 움직임(Hazardous Motion), 위치 추정 손실(Loss of Localization) 또는 보호 기능 장애(Failure of Protective Functions)를 발생시킬 수 있는지 검토해야 한다.

환경 적격성 평가(Environmental Qualification)는 장비가 의도된 운용 조건에 적합한 상태를 유지한다는 것을 입증하여 인증을 지원한다. 시험에는 온도(Temperature), 습도(Humidity), 진동(Vibration), 충격(Shock), 먼지(Dust) 및 수분 침투(Water Ingress)가 포함될 수 있다. IEC 60529는 고체 이물질과 물에 대한 외함 보호 등급(Enclosure Protection Classifications)을 제공한다. 외함 보호 등급(Enclosure Rating)만으로 전체적인 환경 안전(Overall Environmental Safety)이 입증되는 것은 아니다. 센서, 관절, 케이블 및 점검 탑재 장비도 배치 요구사항(Deployment Requirements)에 따라 평가되어야 한다.

사이버보안(Cybersecurity)은 네트워크 침해(Network Compromise)가 로봇의 물리적 동작에 영향을 미칠 수 있기 때문에 안전 인증에서 점점 더 중요한 요소가 되고 있다. IEC 62443은 산업 자동화 및 제어 시스템 사이버보안(Industrial Automation and Control System Cybersecurity)을 위한 프레임워크를 제공한다. 보안 평가(Security Assessment)는 승인되지 않은 명령(Unauthorized Commands), 침해된 소프트웨어(Compromised Software) 및 보호 기능에 대한 간섭(Interference with Protective Functions)을 고려해야 한다. 사이버보안 적합성(Cybersecurity Conformity)과 기능 안전 적합성(Functional Safety Conformity)은 서로 구분되는 활동이지만 보안 장애가 위험한 상황을 발생시킬 수 있는 경우 두 영역의 상호작용을 다루어야 한다.

자율 내비게이션(Autonomous Navigation)은 로봇의 동작이 인지(Perception), 위치 추정(Localization), 계획(Planning) 및 환경 불확실성(Environmental Uncertainty)에 의존하기 때문에 인증 측면에서 어려움을 발생시킨다. 기존 기계류 표준(Traditional Machinery Standards)은 동적 균형(Dynamic Balance)을 유지하는 자율 로봇의 모든 특성을 완전히 다루지 못할 수 있다. 따라서 엔지니어는 적용 가능한 표준을 식별하고 남아 있는 공백(Remaining Gaps)을 문서화해야 한다. 확립된 인증 방법(Established Certification Methods)이 없는 기능에 대해서는 허용 가능한 위험 감소(Acceptable Risk Reduction)를 입증하기 위한 추가 시험과 엔지니어링 근거(Engineering Justification)가 필요할 수 있다.

인공지능(Artificial Intelligence)은 안전 관련 의사결정(Safety-Relevant Decisions)에 영향을 미치는 경우 신중하게 다루어져야 한다. 학습 기반 인지 및 계획 모델(Learned Perception and Planning Models)은 익숙하지 않은 환경 조건에서 서로 다른 성능을 나타낼 수 있다. 인증 증거(Certification Evidence)는 기존의 결정론적 안전 제어(Deterministic Safety Controls)와 동작이 학습 데이터(Training Data)에 의존하는 인공지능 기반 기능(AI-Based Functions)을 구분해야 한다. 인공지능이 충분한 보증(Sufficient Assurance)을 제공할 수 없는 경우 독립적인 보호 메커니즘(Independent Protective Mechanisms)이 위험한 움직임을 제한하고 요구되는 안전 경계(Safety Boundaries)를 유지해야 한다.

기술 문서(Technical Documentation)는 적합성 평가(Conformity Assessment)의 핵심 요소이다. 안전 기술 파일(Safety Technical File)에는 일반적으로 시스템 설명(System Descriptions), 의도된 사용 정의(Intended-Use Definitions), 위험성 평가(Risk Assessments), 설계 사양(Design Specifications), 시험 결과(Test Results) 및 운용 지침(Operating Instructions)이 포함된다. 추적성(Traceability)은 식별된 위험 요소를 보호 조치(Protective Measures) 및 검증 증거(Verification Evidence)와 연결해야 한다. 소프트웨어 버전(Software Versions), 하드웨어 개정 이력(Hardware Revisions) 및 승인된 탑재 장비 구성(Approved Payload Configurations)을 문서화하여 적합성 결론(Compliance Conclusions)이 특정 시스템 구성과 연결된 상태로 유지되도록 해야 한다.

검증 및 유효성 확인(Verification and Validation)은 안전 요구사항이 구현되었고 의도한 대로 작동한다는 객관적인 증거(Objective Evidence)를 제공한다. 검증(Verification)은 설계가 명시된 요구사항을 충족하는지 확인하며, 유효성 확인(Validation)은 보호 조치가 의도된 운용 조건을 적절하게 다루는지 판단한다. 시험에는 정상 운용(Normal Operation), 예측 가능한 오용(Foreseeable Misuse), 구성 요소 고장(Component Faults) 및 환경적 교란(Environmental Disturbances)이 포함되어야 한다. 합격 기준(Acceptance Criteria)과 시험 절차(Test Procedures)는 시험 결과를 적합성 주장(Conformity Claims)의 근거로 사용하기 전에 정의되어야 한다.

독립적인 평가(Independent Assessment)는 제품 범주(Product Category), 관할권(Jurisdiction) 및 적용 가능한 적합성 평가 경로(Conformity Route)에 따라 의무적이거나 유익할 수 있다. 공인 시험기관(Accredited Laboratories), 인증기관(Certification Bodies) 또는 지정된 평가기관(Designated Assessment Organizations)은 기술 문서와 시험 증거를 검토할 수 있다. 그러나 제삼자 시험(Third-Party Testing)이 완전한 제품 인증(Complete Product Certification)을 자동으로 보장하는 것은 아니다. 제조업체는 적용 가능한 의무사항을 식별하고 최종 통합 시스템(Final Integrated System)이 이를 충족하도록 보장할 책임을 계속 부담한다.

상업적 배치(Commercial Deployment) 전에 지역별 규제 요구사항(Regional Regulatory Requirements)을 평가해야 한다. 유럽 시장(European Markets)에서는 적용 가능한 기계류 법규(Machinery Legislation) 및 기타 관련 제품 규정(Product Rules)에 따른 적합성 평가가 필요할 수 있다. 다른 관할권에서는 서로 다른 전기 안전(Electrical Safety), 무선 통신(Radio), 산업 안전(Occupational Safety) 또는 제품 승인(Product Approval) 요구사항을 부과할 수 있다. 따라서 인증 전략(Certification Strategies)은 각 목표 시장(Target Market)에 맞게 개발되어야 한다. 특정 표준이나 지역에서 발급된 인증서(Certificate)가 제한 없는 국제적 적합성(International Compliance)을 보장한다고 가정해서는 안 된다.

인증은 시스템 통합(Integration)도 다루어야 한다. 승인된 로봇 플랫폼(Approved Robot Platform)이라도 추가 장비와 결합되거나 다른 환경에 배치되면 안전하지 않을 수 있기 때문이다. 점검 탑재 장비(Inspection Payloads), 매니퓰레이터(Manipulators), 충전 스테이션(Charging Stations) 및 시설 인터페이스(Facility Interfaces)는 새로운 위험 요소를 발생시킬 수 있다. 시스템 통합업체(System Integrators)는 변경 사항이 이전에 수립된 안전 가정(Safety Assumptions)에 영향을 미치는지 평가해야 한다. 기본 로봇이 관련 적합성 절차(Relevant Conformity Procedures)를 완료했더라도 현장별 평가(Site-Specific Assessments)는 여전히 필요하다.

안전 인증은 일회성 엔지니어링 활동(One-Time Engineering Activity)이 아니다. 소프트웨어 업데이트(Software Updates), 하드웨어 변경(Hardware Modifications), 운용 속도 변화(Changes in Operating Speed) 및 새로운 자율 기능(New Autonomous Capabilities)은 기존 위험성 평가를 변화시킬 수 있다. 구성 관리(Configuration Management)와 변경 관리 절차(Change-Control Procedures)는 추가적인 검증, 유효성 확인 또는 적합성 평가가 언제 필요한지 결정해야 한다. 현장 사고(Field Incidents)와 새롭게 확보된 기술적 증거(Emerging Technical Evidence)도 운용 생애주기(Operational Lifecycle) 전반에 걸친 재평가(Reassessment)에 반영되어야 한다.

성숙한 안전 인증 전략(Mature Safety Certification Strategy)은 규제 분석(Regulatory Analysis), 위험 요소 평가(Hazard Assessment), 기능 안전 엔지니어링(Functional Safety Engineering), 기술 문서화(Technical Documentation), 시험(Testing) 및 생애주기 변경 관리(Lifecycle Change Management)를 통합한다. 그 효과는 무엇이 평가되었고 어떤 조건에서 그 결론이 유효하게 유지되는지를 명확하게 정의하는 데 달려 있다. 사족보행 점검 로봇의 안전 인증은 지속적인 운용 안전 관리(Continuous Operational Safety Management)를 대체하는 수단이 아니라 책임 있는 현장 배치(Responsible Deployment)를 지원하는 증거 기반 프로세스(Evidence-Based Process)로 다루어져야 한다.

## 08.11 Safety Validation

![](images/image11.png){width="7.268055555555556in" height="7.268055555555556in"}

안전 유효성 확인(Safety Validation)은 사족보행 점검 로봇(Quadruped Inspection Robots)이 의도된 운용 조건(Intended Operating Conditions)에서 허용 가능한 위험 경계(Acceptable Risk Boundaries) 내에서 작동할 수 있는지를 입증하는 체계적인 엔지니어링 프로세스(Systematic Engineering Process)이다. 명시된 요구사항이 구현되었는지를 확인하는 검증(Verification)과 달리, 유효성 확인(Validation)은 보호 조치(Protective Measures)가 실제로 위험 요소(Hazards)를 감소시키는지를 평가한다. 이는 객관적인 증거(Objective Evidence)를 통해 안전 아키텍처(Safety Architecture), 기능적 성능(Functional Performance), 환경 조건(Environmental Conditions) 및 운용 절차(Operational Procedures)를 연결한다.

안전 유효성 확인의 기반은 로봇이 어디에서 어떻게 운용될 수 있는지를 설명하는 명확하게 정의된 운용 설계 영역(Operational Design Domain, ODD)이다. 이 영역에는 지형 특성(Terrain Characteristics), 환경 조건(Environmental Conditions), 이동 속도(Movement Speeds), 탑재 장비 구성(Payload Configurations) 및 인간-로봇 상호작용 시나리오(Human Interaction Scenarios)가 포함된다. 유효성 확인은 정상 운용(Normal Operation)과 예측 가능한 이탈 상황(Foreseeable Deviations)을 모두 검토해야 한다. 특정 운용 영역에서 얻은 결과가 상당히 다른 환경에서도 자동으로 유효하다고 간주해서는 안 된다.

안전 요구사항(Safety Requirements)은 시험이 시작되기 전에 측정 가능한 합격 기준(Measurable Acceptance Criteria)으로 변환되어야 한다. 요구사항에는 보호 정지 거리(Protective Stopping Distances), 최대 응답 시간(Maximum Response Times), 안정성 여유(Stability Margins) 및 고장 조건에서 허용되는 움직임(Permitted Movement Under Fault Conditions)이 명시될 수 있다. 각 기준은 관련 운용 상태(Operating State)와 측정 방법(Measurement Method)을 식별해야 한다. 위험 요소, 안전 기능(Safety Functions), 시험 절차(Test Procedures) 및 기록된 결과(Recorded Results) 사이의 추적성(Traceability)은 유효성 확인이 시스템 설계 과정에서 식별된 위험을 다루도록 보장한다.

체계적인 유효성 확인 계획(Structured Validation Plan)은 시험 목적(Test Objectives), 장비 구성(Equipment Configurations), 환경 조건 및 책임자(Responsible Personnel)를 정의해야 한다. 시험 사례(Test Cases)는 대표적인 운용 시나리오(Representative Operating Scenarios)와 발생 가능한 위험 사건(Credible Hazardous Events)을 포함해야 한다. 계획에서는 사전 조건(Prerequisites), 시험 종료 조건(Termination Conditions) 및 예상하지 못한 동작을 처리하기 위한 절차를 수립해야 한다. 신뢰할 수 있는 결론을 뒷받침하기 위해 독립적인 평가(Independent Evaluation)가 필요한 경우 시험 책임은 개발 활동(Development Activities)과 분리되어야 한다.

기계적 안전 유효성 확인(Mechanical Safety Validation)은 구조적 건전성(Structural Integrity), 관절 동작(Joint Behavior), 액추에이터 성능(Actuator Performance) 및 위험한 접촉 가능성(Hazardous Contact Possibilities)을 검토한다. 사족보행 로봇에는 보행 이동(Locomotion)이나 복구(Recovery) 중 예상하지 못한 힘을 발생시킬 수 있는 움직이는 다리(Moving Legs)와 강력한 관절(Powerful Joints)이 포함된다. 시험에서는 기계적 여유 공간(Mechanical Clearances), 보호 덮개(Protective Covers) 및 움직임 제한(Movement Limitations)을 평가해야 한다. 탑재 장비가 로봇의 질량 중심(Center of Mass)을 변화시키거나 추가적인 충돌 표면(Collision Surfaces)을 발생시키는 경우 특별한 주의가 필요하다.

보행 이동 안전 유효성 확인(Locomotion Safety Validation)은 로봇이 의도된 지형 조건에서 허용 가능한 안정성(Acceptable Stability)을 유지하는지를 판단한다. 시험에는 경사면(Slopes), 계단(Stairs), 불규칙한 표면(Uneven Surfaces), 저마찰 바닥(Low-Friction Flooring) 및 서로 다른 지면 재질 사이의 전환(Transitions Between Ground Materials)이 포함되어야 한다. 엔지니어는 차체 자세(Body Orientation), 발 접촉(Foot Contact), 미끄러짐 사건(Slip Events) 및 복구 동작(Recovery Behavior)을 측정해야 한다. 시험에서는 지속적인 보행 이동이 위험해지고 보호 대응(Protective Response)이 필요한 조건도 식별해야 한다.

추락 방지 및 복구(Fall Prevention and Recovery)는 사족보행 로봇이 능동 균형 제어(Active Balance Control)에 의존하기 때문에 별도의 유효성 확인이 필요하다. 외란 시험(Disturbance Tests)에서는 예상하지 못한 접촉(Unexpected Contact), 발 디딤 지점 상실(Foothold Loss), 액추에이터 제한(Actuator Limitations) 및 지형 불규칙성(Terrain Irregularities)을 검토할 수 있다. 복구 기능(Recovery Functions)은 의도하지 않은 다리 움직임(Unintended Leg Movements)과 주변 작업자와의 잠재적인 접촉 가능성을 기준으로 평가되어야 한다. 성공적인 복구 동작(Recovery Maneuver)이라도 허용할 수 없는 2차 위험(Secondary Hazards)을 발생시킨다면 반드시 안전하다고 볼 수는 없다.

비상 정지 유효성 확인(Emergency-Stop Validation)은 명령이 시작되는 시점부터 최종적인 안전 상태(Safe Condition)에 도달할 때까지의 전체 응답을 입증해야 한다. 측정 항목에는 감지 지연(Detection Delay), 제어 처리(Control Processing), 액추에이터 응답(Actuator Response) 및 최종 로봇 움직임(Final Robot Motion)이 포함되어야 한다. 시험은 기립(Standing), 보행(Walking), 회전(Turning) 및 관련된 불안정 자세(Unstable Postures)를 포함해야 한다. 즉각적인 토크 제거(Immediate Torque Removal)가 로봇의 붕괴나 전도를 유발할 수 있으므로 선택된 정지 전략(Stopping Strategy)은 균형 상실(Loss of Balance)과 관련된 위험을 기준으로 평가되어야 한다.

보호 정지 및 속도 제한 기능(Protective Stopping and Speed Limitation Functions)은 대표적인 운용 조건에서 유효성을 확인해야 한다. 엔지니어는 서로 다른 이동 속도(Velocities), 탑재 하중 질량(Payload Masses) 및 지형 마찰 수준(Terrain Friction Levels)에서 실제 정지 거리(Actual Stopping Distances)를 측정해야 한다. 응답 여유(Response Margins)는 센싱 지연(Sensing Delays), 제어 지연 시간(Control Latency) 및 기계적 변동성(Mechanical Variability)을 고려해야 한다. 자율 내비게이션(Autonomous Navigation)이나 상위 수준 계획 소프트웨어(Higher-Level Planning Software)가 부적절한 명령을 생성하더라도 안전 관련 속도 제한(Safety-Related Speed Limits)은 계속 적용될 수 있어야 한다.

인간-로봇 상호작용 유효성 확인(Human-Robot Interaction Validation)은 사람이 로봇의 운용 공간에 진입할 때 보호 조치가 계속 효과적으로 작동하는지를 평가한다. 시험 시나리오에는 보행자 횡단(Pedestrian Crossings), 예상하지 못한 접근(Unexpected Approaches), 부분적인 가림(Partial Occlusion) 및 관절형 다리(Articulated Legs) 주변의 움직임이 포함되어야 한다. 감지 신뢰성(Detection Reliability)과 보호 이격(Protective Separation)은 실제적인 조명 및 가시성 조건(Lighting and Visibility Conditions)에서 측정되어야 한다. 시험에 참여하는 사람(Human Participants)은 통제되지 않은 위험에 노출되어서는 안 된다.

센서 안전 유효성 확인(Sensor Safety Validation)은 인지 시스템(Perception Systems)이 관련 위험 요소를 감지하고 성능이 저하된 운용 조건(Degraded Operating Conditions)을 인식하는 능력을 검토한다. 카메라(Cameras), 라이다(LiDAR), 깊이 센서(Depth Sensors) 및 관성 계측 장치(Inertial Instruments)는 먼지, 반사(Reflections), 진동(Vibration) 또는 낮은 조도(Poor Illumination)에서 서로 다른 방식으로 고장 날 수 있다. 시험에는 센서 가림(Sensor Obstruction), 일관되지 않은 측정값(Inconsistent Measurements) 및 지연된 데이터(Delayed Data)가 포함되어야 한다. 안전이 센서 정보에 의존하는 경우 유효성 확인을 통해 해당 정보가 신뢰할 수 있는 범위(Limits of Dependability)를 확립해야 한다.

위치 추정 및 내비게이션 유효성 확인(Localization and Navigation Validation)은 위치 추정 오류(Position Estimation Errors)로 인해 로봇이 접근 제한 구역(Restricted Locations)이나 위험한 위치(Hazardous Locations)에 진입하는 위험을 다룬다. 대표적인 시험에는 반복적인 복도 구조(Repetitive Corridors), 특징이 부족한 영역(Feature-Poor Areas), 지도 불일치(Map Inconsistencies) 및 통신 중단(Communication Interruptions)이 포함되어야 한다. 엔지니어는 위치 추정 불확실성(Localization Uncertainty)과 이것이 경로 이동 허가(Route Permissions)에 미치는 영향을 평가해야 한다. 신뢰할 수 있는 위치 추정(Reliable Positioning)을 더 이상 유지할 수 없는 경우 로봇은 적절한 보호 대응을 입증해야 한다.

고장 주입(Fault Injection)은 비정상 조건(Abnormal Conditions)에서 시스템 동작을 검토하기 위한 중요한 기법이다. 통제된 시험(Controlled Tests)에서는 센서 연결 해제(Sensor Disconnections), 통신 손실(Communication Loss), 프로세서 과부하(Processor Overload) 및 선택된 액추에이터 고장(Selected Actuator Faults)을 발생시킬 수 있다. 주입된 각 고장에는 정의된 예상 응답(Expected Response)과 측정 가능한 합격 기준(Measurable Acceptance Criteria)이 있어야 한다. 고장 주입은 시험 자체가 작업자나 장비에 허용할 수 없는 위험을 발생시키지 않도록 보호 조치(Safeguards)를 갖춘 상태에서 수행되어야 한다.

전기 및 전원 시스템 유효성 확인(Electrical and Power-System Validation)은 비정상 전압(Voltage Abnormalities), 단락(Short Circuits), 과열(Overheating) 및 예상하지 못한 전원 손실(Unexpected Power Loss)에 대한 보호 기능을 검토한다. 배터리 관리 기능(Battery Management Functions)은 관련 온도(Temperature), 전압(Voltage) 및 전류(Current) 조건에서 시험되어야 한다. 엔지니어는 전원 고장(Power Faults)이 보호 정지(Protective Stopping)나 안정화(Stabilization)를 방해하는지 평가해야 한다. 충전 인터페이스(Charging Interfaces)와 비상 격리 절차(Emergency Isolation Procedures)도 대표적인 운용 조건에서 유효성 확인이 필요하다.

사이버보안 관련 안전 유효성 확인(Cybersecurity-Related Safety Validation)은 디지털 침해(Digital Compromise)가 보호 제어 기능(Protective Control Functions)을 방해할 수 있는지를 검토한다. 시험에는 승인되지 않은 명령 시도(Unauthorized Command Attempts), 비정상 형식의 메시지(Malformed Messages), 통신 방해(Communication Disruption) 및 구성 무결성 검사(Configuration Integrity Checks)가 포함될 수 있다. 목적은 비안전 소프트웨어(Non-Safety Software)나 외부 인터페이스(External Interfaces)가 악의적으로 동작하더라도 안전 경계(Safety Boundaries)가 계속 유효한지를 확인하는 것이다. 보안 시험(Security Testing)은 기능 안전 평가(Functional Safety Assessment)와 연계하여 수행되어야 한다.

환경 유효성 확인(Environmental Validation)은 로봇의 지정된 운용 조건(Specified Operating Conditions) 전반에서 보호 기능이 신뢰할 수 있는 상태를 유지하는지를 평가한다. 온도 변화(Temperature Variation), 습기(Moisture), 먼지(Dust), 진동(Vibration), 전자기 간섭(Electromagnetic Interference) 및 가시성 저하(Reduced Visibility)는 여러 하위 시스템(Subsystems)에 동시에 영향을 미칠 수 있다. 시험에서는 발생 가능성이 있는 복합 환경 영향(Combined Environmental Effects)을 검토해야 한다. 개별 구성 요소의 적격성 시험(Component Qualification Tests)을 통과했다고 해서 통합 로봇(Integrated Robot)이 현장에서 안전한 상태를 유지한다는 것이 자동으로 입증되는 것은 아니다.

시뮬레이션 및 디지털 트윈(Simulation and Digital Twins)은 물리적으로 시험하기 어려운 위험 시나리오(Hazardous Scenarios)를 재현함으로써 유효성 확인 범위(Validation Coverage)를 확대할 수 있다. 물리 기반 모델(Physics-Based Models)은 추락(Falls), 불안정한 발 디딤(Unstable Footholds), 액추에이터 고장(Actuator Faults) 및 보행자와의 상호작용(Pedestrian Interactions)을 검토할 수 있다. 그러나 시뮬레이션 결과(Simulation Results)는 모델 충실도(Model Fidelity)와 가정된 환경 매개변수(Assumed Environmental Parameters)에 의존한다. 시뮬레이션된 안전 동작(Simulated Safety Behavior)에 대한 신뢰를 확보하고 차이점(Discrepancies)을 식별하기 위해서는 물리적 시험(Physical Testing)과 현장 측정(Field Measurements)이 필요하다.

현장 유효성 확인(Field Validation)은 실험실에서 얻은 결과가 실제 배치 조건(Actual Deployment Conditions)에서도 적용 가능한지를 확인한다. 통제된 시범 임무(Controlled Pilot Missions)는 실제적인 지형(Realistic Terrain), 산업 장비(Industrial Equipment), 작업자 활동(Personnel Activity) 및 환경 변화(Environmental Variation)를 점진적으로 도입해야 한다. 엔지니어는 보호 개입(Protective Interventions), 예상하지 못한 정지(Unexpected Stops) 및 예상 동작과의 편차(Deviations from Expected Behavior)를 감시해야 한다. 현장 시험(Field Trials)은 승인된 위험 통제 조치(Approved Risk Controls) 내에서 수행되어야 하며, 검증되지 않은 위험에 작업자를 노출시키는 근거로 사용되어서는 안 된다.

유효성 확인 증거(Validation Evidence)는 결론을 독립적으로 검토하고 재현할 수 있도록 문서화되어야 한다. 기록에는 하드웨어 개정 이력(Hardware Revisions), 소프트웨어 버전(Software Versions), 탑재 장비 구성(Payload Configurations), 시험 조건(Test Conditions), 측정 불확도(Measurement Uncertainty) 및 관측된 결과(Observed Outcomes)가 명시되어야 한다. 실패한 시험(Failed Tests)과 예상하지 못한 동작(Unexpected Behavior)은 보고서에서 제외하지 않고 명확하게 기록해야 한다. 시정 조치(Corrective Actions) 이후에는 식별된 취약점이 해결되었음을 입증하기 위한 적절한 회귀 시험(Regression Testing)을 수행해야 한다.

안전 유효성 확인은 운용 조건과 시스템 구성이 변화하기 때문에 로봇 생애주기(Robot Lifecycle) 전반에 걸쳐 지속된다. 소프트웨어 업데이트(Software Updates), 새로운 센서(New Sensors), 변경된 탑재 장비(Altered Payloads) 및 수정된 보행 이동 알고리즘(Revised Locomotion Algorithms)은 이전의 안전 가정(Safety Assumptions)을 무효화할 수 있다. 변경 관리(Change Management)는 필요한 재유효성 확인(Revalidation)의 범위를 결정해야 한다. 성숙한 유효성 확인 프로세스(Mature Validation Process)는 측정 가능한 요구사항(Measurable Requirements), 대표적인 시험(Representative Testing), 추적 가능한 증거(Traceable Evidence) 및 지속적인 현장 피드백(Continuous Field Feedback)을 결합하여 사족보행 점검 운용(Quadruped Inspection Operations)의 안전에 대한 신뢰를 유지한다.
