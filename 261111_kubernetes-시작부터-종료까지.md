1. 마스터 노드(Control Plane)의 부팅과 정적 Pod (Static Pod)
Kubelet 실행: 마스터 노드의 OS가 켜지면 시스템 데몬(systemd 등)에 의해 kubelet이 가장 먼저 실행됩니다.

Static Pod 감시 (/etc/kubernetes/manifests/):

Kubelet은 설정 파일에 지정된 경로(/etc/kubernetes/manifests)를 주기적으로 감시합니다.

이 디렉터리 안에 있는 YAML 파일(kube-apiserver.yaml, etcd.yaml, kube-controller-manager.yaml, kube-scheduler.yaml)을 읽어들여, API 서버를 거치지 않고도 직접 Pod 형태로 컨트롤 플레인 컴포넌트들을 띄웁니다. 이를 Static Pod이라고 부릅니다.

이 덕분에 쿠버네티스 자체를 관리하는 핵심 컴포넌트들(API 서버, etcd 등)을 쿠버네티스 클러스터 위에서 안전하게 컨테이너로 실행할 수 있습니다.

2. API 서버 활성화와 클러스터 준비
핵심 컴포넌트들이 모두 뜨고 나면, kube-apiserver가 열리면서 쿠버네티스 클러스터의 모든 요청을 받을 준비가 완료됩니다.

이 시점부터 모든 클러스터 내 통신과 상태 변경은 반드시 API 서버를 거치게 됩니다.

3. 워커 노드(Worker Node)의 클러스터 조인
워커 노드에서도 kubelet과 kube-proxy, 그리고 컨테이너 런타임(Containerd, CRI-O 등)이 실행됩니다.

워커 노드의 kubelet은 마스터 노드의 API 서버와 통신하며 자신의 존재를 알리고(Registration), 클러스터의 Node 자원으로 등록됩니다. 이로써 Pod을 받을 준비를 마치게 됩니다.

4. Pod 생성 요청 및 스케줄링 과정 (오케스트레이션)
사용자가 kubectl apply -f deployment.yaml 등으로 Pod 생성을 요청했을 때의 흐름입니다.

API 서버 & etcd: 요청이 kube-apiserver에 전달되면, API 서버는 그 내용을 검증하고 최종 상태(Desired State)를 etcd(데이터베이스)에 저장합니다.

Scheduler의 개입 (kube-scheduler):

스케줄러는 API 서버를 지켜보다가(Watch) 아직 노드가 할당되지 않은 새로운 Pod을 발견합니다.

Pod의 요구 사항(CPU/Memory 요청량,  taint/toleration, nodeSelector 등)과 현재 워커 노드들의 상태를 비교하여 가장 적절한 워커 노드를 선정합니다.

선정된 노드 정보를 API 서버를 통해 etcd에 업데이트합니다.

Controller-Manager의 개입 (kube-controller-manager):

ReplicaSet, Deployment 등의 컨트롤러들이 작동하여 etcd에 기록된 '원하는 상태(Desired State)'와 '실제 상태(Current State)'를 일치시키는 작업을 백그라운드에서 계속 조율합니다.

5. 워커 노드에서의 Pod 실행 (Kubelet과 Container Runtime)
Pod 할당 인지: 스케줄러가 특정 노드(예: worker-node-1)를 지정하면, 해당 노드에서 돌고 있는 kubelet이 API 서버와의 통신(Watch)을 통해 "나한테 새로운 Pod이 할당되었네?"라는 것을 감지합니다.

컨테이너 런타임 호출:

Kubelet은 직접 컨테이너를 띄우지 않고, CNI(Container Network Interface)를 통해 Pod의 네트워크(IP)를 할당받고, CSI(Container Storage Interface)를 통해 필요한 볼륨을 마운트합니다.

그 후 컨테이너 런타임(예: Containerd)에 명령하여 이미지를 다운로드(Pull)하고 컨테이너들을 실제로 생성·실행합니다.

6. 지속적인 관찰과 관리 (Liveness / Readiness Probe)
Pod이 실행된 이후에도 kubelet은 손을 놓지 않고 지속적으로 상태를 모니터링합니다.

작성해주신 대로 Liveness Probe(살아있는지 확인, 실패 시 컨테이너 재시작)나 Readiness Probe(트래픽을 받을 준비가 되었는지 확인) 등을 통해 애플리케이션의 건강 상태를 주기적으로 체크하며 클러스터의 안정성을 유지합니다.

전체적인 메커니즘을 핵심만 요약해서 아주 정확하게 짚어내셨습니다.