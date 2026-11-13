프로메테우스, 그라파나, 앤서블을 연동하여 3대 노드(master, worker1, worker2) 쿠버네티스 클러스터 환경에 모니터링을 구축하고, 그 과정에서 겪었던 트러블슈팅과 접속 방법

Kubernetes 모니터링 스택(Prometheus, Grafana, Ansible) 구축 및 트러블슈팅 종합 가이드
이 문서는 3대 노드(master, worker1, worker2)로 구성된 쿠버네티스 클러스터 환경에서 Ansible과 Helm을 이용해 모니터링 환경을 구축하고, 접속 및 로그인 오류를 해결한 전 과정을 한눈에 볼 수 있도록 정리한 가이드입니다.

1. 사전 환경 및 디렉토리 준비
마스터 노드 IP: 192.168.137.100

작업 디렉토리: ~/k8s-monitoring

배포 네임스페이스: monitoring

그라파나 NodePort: 30000

작업 디렉토리를 생성하고 인벤토리 파일(hosts.ini)을 작성합니다.

Ini, TOML
`[kube-master]
192.168.137.100 ansible_connection=local`

2. Ansible 플레이북 작성 (deploy-monitoring.yaml)
최신 kubernetes.core.helm 모듈의 chart_ref 규격에 맞춘 플레이북 전체 코드입니다.
`YAML
- name: Deploy Helm and Prometheus-Grafana Stack on Kubernetes
  hosts: kube-master
  gather_facts: yes
  tasks:
    - name: Download Helm installation script
      ansible.builtin.get_url:
        url: https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
        dest: /tmp/get_helm.sh
        mode: '0755'

    - name: Execute Helm installation script
      ansible.builtin.command: /tmp/get_helm.sh
      args:
        creates: /usr/local/bin/helm

    - name: Add Prometheus Community Helm repository
      kubernetes.core.helm_repository:
        name: prometheus-community
        repo_url: https://prometheus-community.github.io/helm-charts

    - name: Update Helm repositories
      kubernetes.core.helm:
        name: dummy
        chart_ref: prometheus-community/kube-prometheus-stack
        state: absent

    - name: Create monitoring namespace
      kubernetes.core.k8s:
        name: monitoring
        api_version: v1
        kind: Namespace
        state: present

    - name: Deploy kube-prometheus-stack Helm chart
      kubernetes.core.helm:
        name: monitoring-stack
        chart_ref: "prometheus-community/kube-prometheus-stack"
        release_namespace: "monitoring"
        create_namespace: false
        values:
          grafana:
            service:
              type: NodePort
              nodePort: 30000
          prometheus:
            prometheusSpec:
              serviceMonitorSelectorNilUsesHelmValues: false`

3. 배포 실행 및 파드 상태 확인
마스터 노드에서 플레이북을 실행합니다.

Bash
`ansible-playbook -i hosts.ini deploy-monitoring.yaml`

파드가 모두 정상적으로 올라왔는지 확인합니다.

Bash
`kubectl get pods -n monitoring`

확인 기준: 모든 파드의 상태가 Running (또는 3/3, 2/2)이 될 때까지 기다립니다.

4. 로컬 PC에서 Grafana 웹 접속 방법
로컬 컴퓨터에서 VM 내부의 서비스에 접근하기 위해 SSH 터널링을 사용합니다.

내 로컬 컴퓨터(노트북)의 터미널을 열고 아래 명령어를 입력합니다.

Bash
`ssh -L 30000:localhost:30000 root@192.168.137.100`

웹 브라우저를 열고 주소창에 입력합니다: http://localhost:30000

로그인 계정 입력:

Username: admin

Password: prom-operator

5. 주요 트러블슈팅 모음
1) Helm 배포 시 chart_ref 에러 발생
원인: 최신 Ansible 쿠버네티스 모듈 스펙 변경.

해결: 플레이북 내 kubernetes.core.helm 태스크에서 chart_ref: "prometheus-community/kube-prometheus-stack" 속성을 명시하여 해결.

2) 그라파나 로그인 실패 및 시크릿(Secret) 재설정
원인: 초기 패스워드 시크릿 값이 불일치하거나 반영되지 않음.

해결 방법 (시크릿 삭제 및 재생성):

Bash
`kubectl delete secret monitoring-stack-grafana -n monitoring
kubectl rollout restart deployment monitoring-stack-grafana -n monitoring`

파드가 다시 3/3 Running 상태가 된 후 기본 계정(admin / prom-operator)으로 로그인합니다.