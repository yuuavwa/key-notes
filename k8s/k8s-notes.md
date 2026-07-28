## 1. Cloud Controller Manager(CCM)
LoadBalance 类型的Service需要调用云厂商API创建公网IP
基本流程是
```
用户创建 LoadBalancer 类型的Service
        ↓
kube-apiserver 存储到 etcd
        ↓
Cloud Controller Manager 检测到
        ↓
调用云厂商特定 API
        ↓
创建云负载均衡器 + 公网 IP
        ↓
更新 Service 的 status.loadBalancer.ingress
```
此处的ingress并非k8s原生的Ingress资源的含义

## 2. ClusterRole中update与patch
![](../images/k8s/k8s_notes_pic_001.jpg)

update：PUT请求，全量替换
patch：PATCH请求，修改特定字段

## 3. 容器内的共享内存 /dev/shm占用的内存是计入容器的 request memory的
![](../images/k8s/k8s_notes_pic_002.jpg)

## 4. 动态设备文件默认不占用内存

/dev/下的设备节点本身存在内存文件系统tmpfs中，用多少占多少

![](../images/k8s/k8s_notes_pic_005.jpg)

![](../images/k8s/k8s_notes_pic_003.jpg)

/dev/下其它设备为字符设备

![](../images/k8s/k8s_notes_pic_004.jpg)

## 5. Pod内访问Kubernete API

pod内访问k8s API需要传递ca证书，pod通过声明ServiceAccount后，k8s Admission Controller会自动给pod添加对应权限的volumeMount，挂载到每个容器内部

![](../images/k8s/k8s_notes_pic_006.jpg)

![](../images/k8s/k8s_notes_pic_007.jpg)

这里的kube-api-access-djnm9 整合了serviceAccountToken、configmap、downwardAPI三种数据来源，分别提供了Token(RBAC权限)、kube-root-ca.crt(防止中间人攻击)、namespace(当前pod所在命名空间)，容器内的信息如下：
![](../images/k8s/k8s_notes_pic_008.jpg)

pod内服务代码初始化k8s客户端
```
import (
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/rest"
    "k8s.io/client-go/informers"
    "k8s.io/client-go/tools/cache"
)

func NewK8sClient() (*kubernetes.Clientset, error) {
    var cfg *rest.Config
    var err error
    cPath := os.Getenv("KUBERNETES_CONFIG_PATH")
    if cPath != "" {
        cfg, err = clientcmd.BuildConfigFromFlags("", cPath)
        if err != nil {
            return nil, fmt.Errorf("failed to get cluster config from %q: %w", cPath, err)
        }
    } else {
        cfg, err = rest.InClusterConfig()
        if err != nil {
            return nil, fmt.Errorf("failed to get cluster config: %w", err)
        }
    }
    client, err := kubernetes.NewForConfig(cfg)
    if err != nil {
        return nil, fmt.Errorf("failed to create client: %w", err)
    }

    return client, nil
}

func RunController(clientset kubernetes.Interface) {
    // 获取当前 Pod 的命名空间（从挂载的文件读取）
    namespaceBytes, err := os.ReadFile("/var/run/secrets/kubernetes.io/serviceaccount/namespace")
    namespace := "default"
    if err == nil {
        namespace = string(namespaceBytes)
    }

    klog.Infof("Starting controller in namespace: %s", namespace)

    // 创建 informer 监听 Service 变化
    factory := informers.NewSharedInformerFactoryWithOptions(
        clientset,
        30*time.Second,
        informers.WithNamespace(namespace),
    )

    serviceInformer := factory.Core().V1().Services().Informer()

    serviceInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc: c.handleServiceAdd,
        UpdateFunc: c.handleServiceUpdate,
        DeleteFunc: c.handleServiceDelete,
    })

    // 启动 informer
    stopCh := make(chan struct{})
    factory.Start(stopCh)
    factory.WaitForCacheSync(stopCh)

    <-stopCh
}
```

*注：Downward API由kubelet 主动注入到容器内，与Kubernetes client不同，不经过 API Server 的鉴权*

## 6. k8s client 调试
分集群内(operator/csi插件pod内部)和集群外调试，调用的代码函数参数略微不同，但基本通用
可在集群外先进行调试，再移到内部去
比如获取namespace的uuid
等价于命令行使用
```
kubectl get ns kube-system -o 'jsonpath={.metadata.uid}'
```
集群外代码调试dlv debug
![](../images/k8s/k8s_notes_pic_009.jpg)

执行结果
![](../images/k8s/k8s_notes_pic_010.jpg)

调试代码example：https://github.com/kubernetes/client-go#how-to-use-it

![](../images/k8s/k8s_notes_pic_011.jpg)

集群内：https://github.com/kubernetes/client-go/blob/master/examples/in-cluster-client-configuration

集群外：https://github.com/kubernetes/client-go/blob/master/examples/out-of-cluster-client-configuration

集群内权限流程：
（1）pod配置serviceaccount / role /rolebinding，指定权限
（2）pod内服务通过rest.InClusterConfig()读取容器内部的账号和pki密钥配置等文件初始化k8sclient

集群外，直接读取~/.kube/config 初始化client

## 7. k8s db 操作
列出所有keys
```
etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key --prefix --keys-only \
  get /
```
![](../images/k8s/k8s_notes_pic_012.jpg)

查看特定key取值
```
etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  --prefix --keys-only=false -w json \
  get /registry/namespaces/xstore-xbs
```

![](../images/k8s/k8s_notes_pic_013.jpg)

![](../images/k8s/k8s_notes_pic_014.jpg)

注：可-w指定不同输出信息格式

## 8. Pod命名空间与infra容器
同一个pod内的容器共享ipc/network/uts命名空间
同一个pod下的容器 crictl ps
![](../images/k8s/k8s_notes_pic_015.jpg)

容器使用的命名空间
![](../images/k8s/k8s_notes_pic_016.jpg)

通过ps 查看容器进程，包括infra容器(上述进程号20108)和业务容器

![](../images/k8s/k8s_notes_pic_017.jpg)

通过系统文件查看ns下ipc/net/uts指向同样的内核资源
![](../images/k8s/k8s_notes_pic_018.jpg)

以上可以看出：相同 Pod 的不同容器：net、ipc、uts 的 inode 编号相同，都是软连接到pause沙箱容器进程；不同容器其mnt、pid（默认）、user 的 inode 编号
同一个pod内的容器属于同一个sandbox
![](../images/k8s/k8s_notes_pic_019.jpg)

节点上可通过crictl pods 和 crictl inspectp 查看pod信息
![](../images/k8s/k8s_notes_pic_020.jpg)

实际上这个sandbox即通过infra容器实现pod内共享命名空间
注：手动模拟可通过crictl runp && crictl run --sandbox 模拟一个pod多个容器的场景

## 9. 查看是否为 static pod
static pod是在k8s启动时创建的，启动时会生成对应的清单描述文件 /etc/kubernetes/manifests
![](../images/k8s/k8s_notes_pic_021.jpg)

通过 describe 查看ownerReferences 是否为 Node，如果是则为static pod
![](../images/k8s/k8s_notes_pic_022.jpg)

## 10. 绑定pv与pvc
```
ControllerManager组件NewControllerInitializers
cmd/kube-controller-manager/app/controllermanager.go
->NewControllerInitializers(注册所有的controller)
->startPersistentVolumeBinderController
->pkg/controller/volume/persistentvolume/pv_controller_base.go
->PersistentVolumeController.Run->claimWorker(loop read claimQueue)->updateClaim->syncClaim
    ->PersistentVolumeController.syncUnboundClaim
      ->findBestMatchForClaim->findByClaim->FindMatchingVolume
          ->如果pv是延迟绑定则先进行pod调度确定node位置后再进行pvc和pv的绑定, 此时 PV controller 不处理, 由 scheduler 完成绑定
          ->遍历pv volumes, 过滤pv, 查找容量/模式符合的最小的pv
      ->PersistentVolumeController.bind
          ->updateVolumePhase
          ->bindClaimToVolume
              ->SetMetaDataAnnotation
          ->updateClaimStatus
```

## 11. event 事件保留时间
监测VolumeSnapshot

watch -n 60 -c "date +%T >>/tmp/trace_ss.log; kubectl describe volumesnapshot xstorecsi-pvc-snapshot >> /tmp/trace_ss.log"
![](../images/k8s/k8s_notes_pic_023.jpg)

CreatingSnapshot事件在60m后小时
创建成功后未更新事件列表，等待1h后被清除
```
--event-ttl duration     默认值：1h0m0s
```
https://kubernetes.io/zh-cn/docs/reference/command-line-tools-reference/kube-apiserver/

## 12. 手动查询k8s监控指标
（1）本地启动一个会话方便查询k8s api
kubectl proxy
![](../images/k8s/k8s_notes_pic_024.jpg)

（2）同一节点上另外启动会话(或者proxy后台启动)查询
![](../images/k8s/k8s_notes_pic_025.jpg)

kubelet_volume_stats_xxx : 与pv相关统计

## 13. csi有定时查询NodeGetVolumeStats接口，但是kubelet metrics对应数据为空
查看kubelet日志
![](../images/k8s/k8s_notes_pic_026.jpg)
![](../images/k8s/k8s_notes_pic_027.jpg)

原因：csi接口返回缺少unit
解决：CSI中接口返回新增字段
![](../images/k8s/k8s_notes_pic_028.jpg)

更新后查看node server日志
![](../images/k8s/k8s_notes_pic_029.jpg)

## 14. statefulset和deployment的区别

sts可以拉起有状态服务，pod内部自己判断自己的序号，
比如mysql主备
![](../images/k8s/k8s_notes_pic_030.jpg)
deploy是无状态服务，pod名字随机
![](../images/k8s/k8s_notes_pic_031.jpg)

## 15. 配置独占cpu
（1）kubelet配置cpuManagerPolicy，重启kubelet
![](../images/k8s/k8s_notes_pic_032.jpg)
systemctl restart kubelet; 
查看日志
journalctl -u kubelet -n 100

（2）pod根据规则配置guaranteed pod
request 必须== limit

（3）查看节点上cgroup下pod所在的cpuset情况
![](../images/k8s/k8s_notes_pic_033.jpg)

（4）pod内部查看cpu分配情况
![](../images/k8s/k8s_notes_pic_034.jpg)

注：只是在k8s所在cpu资源池内独占，由k8s控制其它pod不使用对应cpu，但并没从系统层面踢出来，节点上其它服务仍然可能占用该cpu。
![](../images/k8s/k8s_notes_pic_035.jpg)

另：非guaranteed pod比如burstable pod使用cgroup下cpu子系统控制
![](../images/k8s/k8s_notes_pic_036.jpg)
pod id是sandbox id，pod uid才是这里边的目录子串，可通过crictl inspect <containerd id> | grep -i 查询

例如：
![](../images/k8s/k8s_notes_pic_037.jpg)

## 16. configmap变更后，需要重新rolling对应引用的pod

如下rollout
```
kubectl rollout restart sts xstorecsi-controller -nkube-system
kubectl rollout restart ds xstorecsi-node -nkube-system
```
## 17. pod emptyDir所在路径
emptyDir存在pod所在路径下
![](../images/k8s/k8s_notes_pic_038.jpg)
![](../images/k8s/k8s_notes_pic_039.jpg)

注：pod使用的路径跟containerd使用的路径不一致

如果kubelet启动参数没有另外指定root-dir，则使用默认
![](../images/k8s/k8s_notes_pic_040.jpg)

containerd使用如下配置项
![](../images/k8s/k8s_notes_pic_041.jpg)

## 18. logs 查看上次崩溃日志
pod中容器的服务异常重启，查看上次奔溃或者异常退出的日志
通过 kubelet logs --previous
![](../images/k8s/k8s_notes_pic_042.jpg)

## 19. helm uninstall 后，release 卡在uninstalling 没法结束

![](../images/k8s/k8s_notes_pic_043.jpg)

解决：确认所有资源已经删除后，找到helm记录元数据的secret进行删除，uninstalling状态会自动结束 
```
kubectl get secret -n xstore-xbs | grep "sh.helm.release.v1.xstor-csi-driver"
```
![](../images/k8s/k8s_notes_pic_044.jpg)
```
kubectl delete secret sh.helm.release.v1.xstor-csi-driver.v1 -nxstore-xbs
kubectl delete secret sh.helm.release.v1.xstor-rd0.v1 -nxstore-xbs
```
![](../images/k8s/k8s_notes_pic_045.jpg)
