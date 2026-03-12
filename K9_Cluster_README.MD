# K9 Cluster - Kubernetes Simulator Dashboard

A web-based simulation of the K9s terminal UI for Kubernetes clusters. This application provides an interactive learning environment that mimics the real K9s experience without requiring an actual Kubernetes cluster.

## 🌐 Live Demo

**URL:** https://local-cluster-ui.preview.emergentagent.com

---

## 📖 User Instructions

### Getting Started

1. Open the application URL in your browser
2. The dashboard loads with the **Pods** view by default
3. Use the left sidebar to navigate between different resource types

### Navigation

| Location | Action |
|----------|--------|
| **Left Sidebar** | Click on resource type (Nodes, Pods, Deployments, Services, Namespaces) |
| **Resource Table** | Single-click to select a row |
| **Resource Table** | Double-click to open detail panel |
| **Filter Bar** | Type to search/filter resources |
| **Namespace Dropdown** | Filter resources by namespace (top-right) |

---

## 🎮 Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `↑` / `↓` | Navigate up/down through resource rows |
| `Enter` | Open detail panel for selected resource |
| `Esc` | Close detail panel |
| `/` | Focus the filter/search input |
| `:` | Focus the command bar |
| `r` | Refresh current view |
| `1` | Switch to Nodes view |
| `2` | Switch to Pods view |
| `3` | Switch to Deployments view |
| `4` | Switch to Services view |
| `5` | Switch to Namespaces view |

---

## 🔧 Pod Management Actions

When viewing pod details (double-click on any pod), you have access to the following actions:

### Restart Pod
- **Button:** Cyan colored with rotate icon (⟳)
- **Location:** Detail panel → ACTIONS section → First button
- **Behavior:** 
  1. Click "Restart" button
  2. Confirmation modal appears: "Are you sure you want to restart pod?"
  3. Click "Confirm" to execute
  4. Success message displays in green
  5. Pod logs refresh automatically

### Delete Pod
- **Button:** Red colored with trash icon (🗑)
- **Location:** Detail panel → ACTIONS section → Second button
- **Behavior:**
  1. Click "Delete" button
  2. Warning modal appears (red): "Are you sure you want to delete pod? This action cannot be undone."
  3. Click "Confirm" to execute
  4. Success message displays
  5. Detail panel closes automatically
  6. Pod list refreshes

### Describe Pod
- **Button:** Purple colored with document icon (📄)
- **Location:** Detail panel → ACTIONS section → Third button
- **Behavior:**
  1. Click "Describe" button
  2. Action executes immediately (no confirmation needed)
  3. Success message displays with pod description info

### Action Button Layout
```
┌─────────────────────────────────────────────┐
│  ACTIONS                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │⟳ Restart │  │🗑 Delete │  │📄 Describe│  │
│  │  (cyan)  │  │  (red)   │  │ (purple) │  │
│  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────┘
```

---

## 📊 Available Views

### 1. Nodes View
- Shows all cluster nodes (control-plane and workers)
- Displays: Name, Status, Role, Age, Version, Internal-IP
- Real-time CPU and Memory usage bars
- Double-click for node details (OS, kernel, container runtime, capacity)

### 2. Pods View
- Lists all pods across namespaces
- Displays: Namespace, Name, Ready, Status, Restarts, Age, IP, Node
- Filter by namespace using dropdown
- Double-click for pod details, metrics, logs, and **actions**

### 3. Deployments View
- Shows all deployments
- Displays: Namespace, Name, Ready, Up-to-date, Available, Age, Image
- Double-click for deployment details

### 4. Services View
- Lists all services
- Displays: Namespace, Name, Type, Cluster-IP, External-IP, Ports, Age
- Double-click for service details

### 5. Namespaces View
- Shows all namespaces
- Displays: Name, Status, Age

---

## 🖥️ Simulated Cluster Details

### Cluster: k9s-test-01

| Property | Value |
|----------|-------|
| Kubernetes Version | v1.29.2 |
| K9s Version | v0.32.4 |
| Context | kind-k9s-test-01 |
| Nodes | 3 (1 control-plane, 2 workers) |

### Nodes
| Name | Role | Status |
|------|------|--------|
| k9s-test-01-control-plane | control-plane | Ready |
| k9s-test-01-worker-1 | worker | Ready |
| k9s-test-01-worker-2 | worker | Ready |

### Sample Deployments
| Name | Namespace | Replicas | Image |
|------|-----------|----------|-------|
| nginx | default | 3 | nginx:latest |
| redis | default | 1 | redis:7-alpine |
| demo-webapp | default | 2 | hashicorp/http-echo:latest |
| coredns | kube-system | 2 | registry.k8s.io/coredns/coredns:v1.11.1 |

### Services
| Name | Namespace | Type | Ports |
|------|-----------|------|-------|
| nginx | default | ClusterIP | 80/TCP |
| redis | default | ClusterIP | 6379/TCP |
| demo-webapp | default | ClusterIP | 5678/TCP |
| kube-dns | kube-system | ClusterIP | 53/UDP,53/TCP |

---

## 🎯 Quick Start Guide

### View Pods and Manage Them
```
1. Open https://local-cluster-ui.preview.emergentagent.com
2. Click "Pods" in left sidebar (or press "2")
3. Double-click on any pod (e.g., nginx-xxx)
4. View pod info, metrics, and logs in detail panel
5. Use action buttons to Restart/Delete/Describe
```

### Filter Pods by Namespace
```
1. Go to Pods view
2. Click namespace dropdown (top-right, shows "all")
3. Select specific namespace (e.g., "default", "kube-system")
4. Table filters to show only pods in that namespace
```

### Search for Resources
```
1. Press "/" or click the filter bar
2. Type search term (e.g., "nginx", "redis", "coredns")
3. Table filters in real-time
4. Press "Esc" to clear and exit filter
```

### Use Command Bar
```
1. Press ":" to focus command bar
2. Type resource shortcut:
   - "po" or "pods" → Pods view
   - "no" or "nodes" → Nodes view
   - "deploy" → Deployments view
   - "svc" → Services view
   - "ns" → Namespaces view
3. Press Enter to switch view
```

---

## ⚠️ Important Notes

- **All data is simulated** - No real Kubernetes cluster is connected
- **Actions are simulated** - Delete/Restart don't affect real resources
- **Metrics fluctuate randomly** - CPU/Memory values simulate real behavior
- **Logs are sample data** - Generated based on pod type (nginx, redis, etc.)

---

## 🛠️ Technical Stack

- **Frontend:** React 19, TailwindCSS, Lucide Icons
- **Backend:** FastAPI (Python)
- **Theme:** Tokyo Night (dark terminal aesthetic)
- **Font:** JetBrains Mono

---

## 📚 Learning Resources

- [K9s Official Documentation](https://k9scli.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kind - Kubernetes in Docker](https://kind.sigs.k8s.io/)

---

**Devops Lab** | K9 Cluster Simulator
