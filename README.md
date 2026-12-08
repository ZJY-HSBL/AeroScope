<p align="center">
  <img src="docs/branding/logo.png" alt="AeroScope logo" width="230">
</p>

# AeroScope

**UAV atmospheric and spectrum monitoring dashboard · 无人机大气环境与电磁频谱监测平台**

Vue 3 frontend for UAV monitoring, with flight tracks, air-quality charts, spectrum waterfalls and device maintenance pages.

无人机巡检监测前端，包含飞行轨迹地图、空气质量图表、频谱瀑布图和设备运维页面。

## Features

- Unified operational dashboard / 综合运行看板
- Air-quality monitoring and analysis / 空气质量监测与分析
- UAV map and trajectory visualization / 无人机地图与轨迹可视化
- Spectrum waterfall visualization / 电磁频谱瀑布图
- Device operations and maintenance / 设备运维
- Login and route protection / 登录与路由守卫
- Local mock data and API abstraction / 本地 Mock 与 API 抽象
- WebSocket proxy support for spectrum streaming / 频谱 WebSocket 开发代理

## Tech Stack

- Vue 3
- Vite
- Vue Router
- Element Plus
- ECharts
- Leaflet

## Quick Start

Requirements: Node.js 20.19+ or 22.12+.

```bash
npm ci
npm run dev
```

Production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Architecture

```text
src/
├── api/          # API clients and request helpers
├── assets/       # Shared assets and styles
├── components/   # Reusable UI components
├── layouts/      # Application shell
├── mock/         # Local development data
├── router/       # Routes and authentication guards
└── views/        # Dashboard, air quality, UAV, spectrum and O&M pages
```

Development-only backend and WebSocket traffic is proxied by Vite. The current local proxy target is `http://localhost:8081`; environment-specific endpoints should remain outside application source code.

## Verification

Every push and pull request runs a clean dependency install and production build through GitHub Actions.

## Scope

This repository contains the frontend monitoring application. Backend services, device-side telemetry, authentication infrastructure, and production deployment configuration are separate concerns.
