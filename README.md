# Finanza Quantitativa — Lavoro di gruppo (A.A. 2026/2027)

Repo per il lavoro di gruppo di **Finanza Quantitativa** (CLEMIF, Tor Vergata), fatto in MATLAB su 5 titoli S&P 500 (AMZN, KMB, PGR, UDR, TROW) dal 3 gennaio 2010 al 10 novembre 2026.

Per vedere il codice completo scarica lo ZIP qui nella repo: dentro ci sono lo script MATLAB, le funzioni che abbiamo usato e i grafici.

- **Univariata (AMZN):** test di Cochrane su p_t, modelli con media costante o ARMA, innovazioni normali o t di Student e varianza GARCH, GJR-GARCH ed EGARCH.
- **Multivariata (5 titoli):** confronto tra DCC e RiskMetrics (lambda = 0,06) su varianze, covarianze e correlazioni, più copula t di Student su (y_1t, y_2}) con correlazione e dipendenza di coda.
- **Previsione *out-of-sample*:** finestra mobile $T = 3000 (ristima ogni 22 sedute) su VaR (5%) e varianza, con check loss, QLIKE, MSFE e test di Diebold–Mariano (kernel di Bartlett).
- **File:** lo ZIP con codice, funzioni e grafici;
