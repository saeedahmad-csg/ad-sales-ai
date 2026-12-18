# AdSales AI — Advertising Sales Predictor

An interactive machine learning web application that predicts product sales from advertising budgets across **TV**, **Radio**, and **Newspaper** channels using a degree-2 polynomial regression model.

## Architecture
- **Model Training (`train_model.py` / `train_model.mjs`)**: Fits a degree-2 polynomial regression on `advertising.csv` and exports model coefficients and evaluation metrics into `model_output/`.
- **Web App (`sales-predictor/`)**: Built with Next.js 16, React 19, Tailwind CSS v4, and Chart.js (`react-chartjs-2`) for interactive budget simulation and diminishing-returns visualization.

## Getting Started

```bash
cd sales-predictor
npm install
npm run dev
```

To retrain the model:
```bash
cd sales-predictor
npm run train
```
