# Exercise 6.2 — ALB with Listener and Target Group - by Pablo

**Course:** Optimizaciones y Despeño — Cloud Deployment Automation  
**Session:** 6 — May 31, 2026

## Overview

This project provisions an Application Load Balancer (ALB) in front of an existing EC2 instance running a video-transcoding API. The VPC, subnets, and EC2 instance are created by the `setup/` workspace; the root workspace adds the ALB layer using data sources to look up existing resources by tag.

## Evidence

### [terraform state list](/evidence/state-list.txt)

### [terraform output](/evidence/outputs.txt)


