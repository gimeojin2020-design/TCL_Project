# ⚡ Semiconductor Design Automation (EDA) & TCL Project

![Language](https://img.shields.io/badge/Language-C%20%7C%20Tcl-blue?style=flat-square)
![Environment](https://img.shields.io/badge/Environment-Linux%20%7C%20UCRT64-green?style=flat-square)
![Build](https://img.shields.io/badge/Build-Makefile-orange?style=flat-square)
![Topic](https://img.shields.io/badge/Domain-Semiconductor%20Design%20Automation-purple?style=flat-square)

> **C언어 심화 프로젝트 — 반도체 설계 자동화(EDA) 기초 환경 구축 및 스크립팅 실습**  
> 😊 **202633466 김어진** | 가천대학교 반도체설계학과

---

## 📌 프로젝트 개요 (Overview)

현대 초미세 반도체 설계(VLSI) 공정에서는 수억~수십억 개의 트랜지스터를 수동으로 배치·검증하는 것이 불가능하므로, **반도체 설계 자동화(Semiconductor Design Automation, EDA)** 툴과 스크립트 기반 워크플로우가 필수적입니다.

본 저장소는 C언어 심화 수업의 일환으로, 실제 반도체 설계 현업에서 표준으로 활용되는 **Linux 환경 제어, Tcl(Tool Command Language) 스크립팅, Makefile 빌드 자동화**를 단계별로 학습하고 실습 코드를 아카이빙하기 위해 구성되었습니다.

---

## 📂 디렉토리 구조 (Repository Structure)

```text
TCL_Project/
├── 0_DOCS/          # 개념 정리, 실습 문서 및 레퍼런스 자료 (TOC 등)
├── 1_LINUX/         # Linux CLI 기본 명령어, 파일 시스템 및 쉘 환경 실습
├── 2_TCL/           # EDA 툴 제어용 Tcl 문법, 변수/제어문, 파일 입출력 스크립트
├── 3_MAKEFILE/      # C 소스 코드 컴파일 및 설계 플로우 자동화를 위한 Makefile
├── LICENSE          # 프로젝트 라이선스
└── README.md        # 프로젝트 소개 및 문서