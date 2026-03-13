# DMA Data Transfer Simulation

This project is a web-based simulation tool designed to analyze different DMA (Direct Memory Access) data transfer techniques. It compares Burst Mode and Cycle Stealing Mode to evaluate system performance metrics such as CPU utilization, throughput, and bus occupancy.

The project demonstrates how different DMA modes impact system efficiency and processor performance.

## Features

- Simulation of DMA data transfer modes
- Comparison between Burst Mode and Cycle Stealing Mode
- Calculation of performance metrics
- Interactive web interface
- Visual representation using graphs

## Technologies Used

- Python
- Flask
- HTML
- CSS
- JavaScript

## Project Structure

dma-data-transfer-simulation
│
├── app.py # Flask backend server
├── main.py # Simulation calculations
├── static/
│ ├── index.html # Frontend interface
│ ├── script.js # Client-side logic
│ └── style.css # UI styling
│
├── Figures # Graphs and diagrams
│ ├── Pathway Diagram
│ ├── Meta Ads Bar Chart
│ └── Engagement Scatter Plot


## How It Works

The simulation accepts input parameters such as:

- Data size
- CPU clock speed
- Bus width
- Memory cycle time
- I/O transfer rate

Based on these parameters, the system calculates:

- CPU Utilization
- Throughput
- Bus Occupancy
- Transfer Time

The results help analyze the efficiency of DMA transfer modes in computer architecture.

## Application

This project is useful for:

- Computer Architecture learning
- Performance analysis of DMA systems
- Educational demonstrations

## Author

**Sandeep Sagar**  
Computer Science Undergraduate
