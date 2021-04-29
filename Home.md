
$$
\newcommand{\xona}[1][t]{{ona}_{#1}}
\newcommand{\xrona}[1][t]{rona_{#1}}
\newcommand{\xy}{\mathit{y}}
\newcommand{\xyfwl}{\mathit{y}^\mathrm{fws}}
\newcommand{\xpy}{\mathit{py}}
\newcommand{\xny}{\mathit{ny}}
\newcommand{\xlcy}{\mathrm{lcy}}
\newcommand{\xhcy}{\mathrm{hcy}}
\newcommand{\xfcy}{\mathrm{fcy}}
\newcommand{\xxpvc}[1]{{\mathit{pvc}^0_{#1}}}
\newcommand{\xrepay}[1][t]{\theta_{lp}}
\newcommand{\xrepayk}[1]{\theta_{lp}^{#1}}
\newcommand{\xrecover}[1][t]{\theta_{lnc}}
\newcommand{\xrecover}[1][t]{\theta_{lnc}}
\newcommand{\xwoffdown}[1][t]{\theta_{lnw}}
\newcommand{\xrd}[1][t]{\mathit{rd}_{#1}}
\newcommand{\xrl}[1][t]{\mathit{rl}_{#1}}
\newcommand{\xrnewl}[1]{\mathit{rl}^{\Delta}_{#1}}
\newcommand{\xrlss}{\mathit{rl}}
\newcommand{\xl}[1][t]{\mathit{l}_{#1}}
\newcommand{\xlk}[2]{\mathit{l}_{#1}^{#2}}
\newcommand{\xd}[1][t]{\mathit{d}_{#1}}
\newcommand{\xdo}[2]{\mathit{d}^{0 #2}_{#1}}
\newcommand{\xnewl}[2]{\mathit{l}^{\Delta #2}_{#1}}
\newcommand{\xlp}[1][t]{\mathit{lp}_{#1}}
\newcommand{\xlpk}[2]{\mathit{lp}^{#2}_{#1}}
\newcommand{\xlpo}[2]{\mathit{lp}^{0 #2}_{#1}}
\newcommand{\xlc}[1][t]{\mathit{lc}_{#1}}
\newcommand{\xlco}[2]{\mathit{lc}^{0 #2}_{#1}}
\newcommand{\xle}[1][t]{\mathit{le}_{#1}}
\newcommand{\xln}[1][t]{\mathit{ln}_{#1}}
\newcommand{\xlno}[1][t]{\mathit{ln}^0_{#1}}
\newcommand{\xlo}[1][t]{\mathit{l}^{\,0}_{#1}}
\newcommand{\xlnc}[1][t]{\mathit{lnc}_{#1}}
\newcommand{\xlnco}[1][t]{\mathit{lnc}^0_{#1}}
\newcommand{\xlnw}[1][t]{\mathit{lnw}_{#1}}
\newcommand{\xlnwo}[1][t]{\mathit{lnw}^0_{#1}}
\newcommand{\xlgd}{\lambda}
\newcommand{\xclr}[1][t]{q_{#1}}
\newcommand{\xall}[1][t]{\mathit{a}_{#1}}
\newcommand{\xpvc}[1][t]{\mathit{pvc}_{#1}}
\newcommand{\xpvx}[1][t]{\mathit{pvx}_{#1}}
\newcommand{\xwoff}[1][t]{\mathit{w}_{#1}}
\newcommand{\xnewall}[2]{\mathit{a}_{#1}^{\Delta #2}}
\newcommand{\xdisc}[2]{\mathit{\delta}_{#1,#2}}
\newcommand{\xdiscxx}[2]{\mathit{\delta}_{#1,#2}^{**}}
\newcommand{\xbk}[1][t]{\mathit{bk}_{#1}}
\newcommand{\xnewbk}[1][t]{\mathit{bk}_{#1}^\Delta}
\newcommand{\xpie}[1][t]{\Pi_{#1}}
\newcommand{\xj}[1][t]{j_{#1}}
\newcommand{\xjl}[1][t]{jl_{#1}}
\newcommand{\xjd}[1][t]{jd_{#1}}
\newcommand{\xsigma}[1]{\sigma_{#1}}
\newcommand{\xe}[1][t]{e_{#1}}
\newcommand{\xemphk}{\color{red}{k}}
\newcommand{\xrbk}[1][t]{\mathit{rbk_{#1}}}
\newcommand{\xss}{\mathit{ss}}
\newcommand{\xrec}[1][t]{\mathit{rec}_{#1}}
\newcommand{\xcar}[1][t]{{car}_{#1}}
\newcommand{\xcartar}[1][t]{{car}_{#1}^{\mathrm{tar}}}
\newcommand{\xcarmin}[1][t]{{car}_{#1}^{\mathrm{min}}}
\newcommand{\xcarbfr}[1][t]{{car}_{#1}^{\mathrm{bfr}}}
\newcommand{\xrw}[1][t]{\mathit{rw}_{#1}}
\newcommand{\xtrn}[2]{\mathit{trn}^{\,#2}_{\,#1}}
\newcommand{\xvel}[2]{\mathit{vel}^{\,#2}_{\,#1}}
\newcommand{\xshock}[2]{\varepsilon_{#2,\, #1}}
\newcommand{\xk}{{\color{Apricot}{k}}}
\newcommand{\xrx}[1][t]{{rx}_{#1}}
\newcommand{\xnewln}[1][t]{ln^\Delta_{#1}}
\newcommand{\xnewlnk}[2]{ln^{\Delta #2}_{#1}}
\newcommand{\xlprec}[1][t]{lp^\mathrm{rec}_{#1}}
\newcommand{\xlpreco}[1][t]{lp^{0\, \mathrm{rec}}_{#1}}
\newcommand{\xlnrec}[1][t]{ln^\mathrm{rec}_{#1}}
\newcommand{\xlnreco}[1][t]{ln^{0\, \mathrm{rec}}_{#1}}
$$

# Balance Sheet Modules

## Overview

##### Loan Portfolio and Loan Performance 

* Multiperiod Loans
* Credit Risk and Loan Performance
* Allowances, provisioning, write-offs
* Portfolio segmentation

##### Bank Capital 

* Internal and External Capital Flows
* Components of Period Profit/Loss
* Regulatory indicators

##### Exchange Rate Valuation 

- Dollarization of Loan Portfolio
- Open Net Foreign Positions
- Impact on Profits and Bank Capital

##### Feedback Loops 

* Capital Adequacy Risk Surcharge

---

## Simplified Balance Sheet 

| | Assets   |     Liabilities |   |
|:---|:---|---:|---:|
| $\xle$ | Net loans | Non-equity liabilities | $\xd$ |
| $+\ \xl$ | Gross loans | Bank capital | $\xbk$ |
| $-\ \xall$ | Allowances for credit losses | ||
| $\xona$ | Other net assets | ||


---

## Multiperiod Loans as Loans with Exponential Paydown

* Real-world loan portfolios include a whole range of loan durations
* Model the average duration using a portfolio with geometrically decaying paydowns [^1]
* One-parameter recursive representation (great analytically tractability)
* Calibrate Macaulay duration

[^1]: For instance, Rudebusch and Swanson (2008) Examining the bond premium puzzle with a DSGE model. JME 55 (2008), S111--S126

---

#### Lifetime of a Single Riskless Loan (Static Riskless Pool) 

|                           | Origination   | Time 1                                        | Time 2    | ... |
|---                        |:---:          |:---:                                          |:---:      |---  |
|Closing book value         | $\xl[]$     | $\left(1-\theta\right) \xl[]$        | $\left(1-\theta\right)^ 2 \xl[]$ | ... |
|Paydown                    |               | $\theta\  \xl[]$              | $\theta \left(1-\theta\right) \xl[]$ | ... |
|Interest                   |               | $\xrl[0] \, \xl[]$              | $\xrl[1] \left(1-\theta\right) \xl[]$ | ... |
|Total cash flow generated  |               | $\left(\theta + \xrl[0] \right) \xl[]$ | $\left(\theta+\xrl[1]\right)\left(1-\theta\right) \xl[0]$ | ... |

The interest rate $\xrl$ may vary over time (adjustable rates)

---

#### Calibrating Loan Duration

Steady-state [Macaulay duration](https://en.wikipedia.org/wiki/Bond_duration)

<br/>

$$
MD \quad =\quad 1\cdot \frac{\theta + \xrlss}{1 + \xrlss} \quad +\quad 2\cdot \frac{\left(\theta + \xrlss\right) \left(1-\theta\right) }{\left(1 + \xrlss\right)^ 2} \quad + \quad \cdots \quad = \frac{1+\xrlss}{\theta+\xrlss}
$$


---

#### Time Evolution of a Dynamic Riskless Loan Portfolio

**Dynamic** here means inclusive of the inflow of new loans

Assuming no credit events and no exchange rate valuation

$$
\xl = (1 - \theta) \xl[t-1] + \xnewl{t}{ }
$$

Time $t$ cash flows generated by loan portfolio $\xl$ collected at $t+1$

$$
\xl \left( \theta + \xrl[t-1] \right)
$$

The effective interest rate on the stock of outstanding loans (stock rate), $\xrl$ may vary over time and be largely disconnected from $\theta$ in general

---

## Credit Risk and Loan Performance

* First, introduce a theoretical structure that is analytically tractable
* Distinguish between **actual** performance and **recognized** performance
* Major bottleneck: Calculation of allowances and the associated present values[^ 2]
* Trick up our sleeve: Make losses proportional not to the book value but the present value
* Later, adjust the processes to reconcile the model behavior with the observed data

[^2]: For instance, Duffie and Singleton (1999) Modeling Term Structure of Defaultable Bonds. *The Review of Financial Studies*, 12(4).

---

## Credit Risk and Loan Performance 

**Static** snapshot of possible paths


```mermaid
graph LR
A((.Origination.)) --> BB{ }
BB -->|1-q| P[.Performing.] --> C((.Paydown.));
BB -->|q| D[.Nonperforming.]
D --> DD{ }
DD -->|1-lambda| R[.Recovery Buffer.] -->Q((.Recovery.))
DD -->|lambda| E[.Write-off Buffer.] --> F((.Write-off.))
classDef default fill:#bdd39d, color:#394a58, stroke:#bdd39d, font-family: Fira Sans, font-size: 16px
classDef startEnd fill:#135c2a, color:#dcdce6, stroke:#135c2a, font-family: Fira Sans, font-size: 16px, font-weight:normal
class A startEnd
class C startEnd
class F startEnd
class Q startEd
```

---

#### Categorization of Gross Loans 

Gross loans are categorized as performing, $\xlp$, and nonperforming,
$\xln$

$$
\xl = \xlp + \xln
$$

Non-performing loans break down into a recovery buffer (to be gradually recovered, i.e. generating cashflows), $\xlnc$,
and a write-off buffer (to be gradually completely written-off), $\xlnw$ 

$$
\xln = \xlnc + \xlnw
$$

Do not think of individual loans as being classified $\xlnc$ or $\xlnw$;
rather the book value of each loan is split between these two categories

Total pool of loans generating cash flows

$$
\xlc = \xlp + \xlnc
$$

---

####  Flow in Gross Loan Portfolio Based on Actual Performance

| Portfolio division | Cash Flows | Credit event |
|--- |--- |--- |
| Performing $\xlp$ | Paydown, interest | (outflow) $\xnewln=\xclr \ \xlpo{t}{} \to$ |
| Nonperforming recovery buffer $\xlnc{}$ | Collections, repossession, resale | (inflow) $\to (1-\xlgd)\ \xnewln$ |
| Nonperforming writeoff buffer $\xlnw{}$ | None | (inflow) $\to \xlgd\ \xnewln$ |



---

#### Time Evolution of a Dynamic Risky Loan Portfolio

##### Actually Performing Loans

Assuming no exchange rate valuation

**Closing** balance rolled over from previous time $t-1$ 

$$
\xlp[t-1]
$$

**"Opening"** balance at new time $t$: new information arrives, adjust the balance for new information

$$
\xlpo{t}{}=\xlp[t-1] - \xnewln
$$

**Throughout-period** cash flows generated by the portfolio: paydown plus interest income

$$
\left( \xrepay[t-1] + \xrl[t-1] \right) \, \xlpo{t}{}
$$

**Closing** balance after paydown and inclusive of new lending

$$
\xlp=(1-\xrepay[t-1]) \, \xlpo{t}{} + \xnewl{t}{}
$$

---

#### Time Evolution of a Dynamic Risky Loan Portfolio

##### Actually Nonperforming Loans: Recovery Buffer

Assuming no exchange rate valuation

**Closing** balance rolled over from previous time $t-1$ 

$$
\xlnc[t-1]
$$

**"Opening"** balance at new time $t$: new information arrives, adjust the balance for new information

$$
\xlnco = \xlnc[t-1] + (1-\xlgd) \, \xnewln
$$

**Throughout-period** cashflows generated by the recovery buffer 

$$
\xrec \, \xlnco
$$

The recovery rates are mimicked by hypothetical paydowns $\xrecover$ (may be different from $\xrepay$) and interest payments; this assumption is
to 

* distribute the collections, repossession of collateral and/or resale
over time 

* preserve the net value (that is why we include the interest
payments)

$$
\xrec = \xrecover[t-1] + \xrl[t-1]
$$

**Closing** balance after recovery cash flows

$$
\xlnc=(1-\xrecover) \, \xlnco
$$


---

#### Time Evolution of a Dynamic Risky Loan Portfolio

##### Actually Nonperforming Loans: Write-Off Buffer

Assuming no exchange rate valuation

**Closing** balance rolled over from previous time $t-1$ 

$$
\xlnw[t-1]
$$

**"Opening"** balance at new time $t$: new information arrives, adjust the balance for new information
$$
\xlnwo=\xlnw[t-1] + \xlgd \ \xnewln
$$

**Throughout-period** write-offs

$$
\xwoff
$$

**Closing** balance 

$$
\xlnw=\xlnwo - \xwoff
$$

---

#### Time Evolution of a Dynamic Risky Loan Portfolio

##### Recognized performing loans

$$
\xlpreco =  \xlpo{t}{} + \xnewln  \\[10pt]
\xlprec = \xlp + \xnewln
$$

##### Recognized nonperforming loans

$$
\xlnreco =  \xlo - \xlpreco  \\[10pt]
\xlnrec = \xl - \xlprec
$$

---

## Allowances, Provisioning and Write-offs

The stock of allowances, $\xall$, is determined by expected credit losses each period;
the balancing item here is the impact of changes in allowances on period
profit/loss after correction for write-offs

$$
\xall = \xall[t-1] - \xwoff + \xnewall{t}{ }
$$

* $\xall$ is the stock of allowances for expected credit losses

* $\xwoff$ is period write-offs (flow)

* $\xnewall{t}{ }$ is the impact of new provisions (flow) on period profit/loss

---

#### Conceptual Definition of Allowances 

The conceptual definition for allowances for loan losses, $\xall$, is the
difference between 

* the present value of contractual cashflows; and

* and the present value of the expected cash flows (considering the expectations of credit events)

with either of these evaluated for the current (static) pool of loans.


---

#### Formal Definition of Allowances in our Framework 

Because the write-off buffer, $\xlnw$, has no recovery at all, the allowances can be
expressed as

$$
\xall = \xpvc \, \xl - \xpvx \, \left( \xlp + \xlnc \right) = \xpvc \, \xl - \xpvx \, \xlc
$$

where 

* $\xpvc$ is the PV of contractual cashflows normalized for a unit sized portfolio of loans

* $\xpvx$ is the PV of expected cashflows normalized for a unit sized portfolio of loans

---

#### Present Value of Contractual Cash Flows 

Present value of contractual cash flows from a static pool of unit size
(dropping the expectations operator)

<br/>

$$
\begin{aligned}
\xpvc & = \xdisc{t}{t+1} \left( \xrepay + \xrl \right) \\[5pt]
& +\ \xdisc{t}{t+2} \left( 1 - \xrepay \right) \left( \xrepay + \xrl[t+1] \right) \\[5pt]
& +\ \xdisc{t}{t+3} \left( 1 - \xrepay \right)^ 2 \left( \xrepay + \xrl[t+2] \right) \\[5pt]
& +\ \cdots
\end{aligned}
$$

with the discount factors given by

$$
\begin{gathered}
\xdisc{t}{t+1} = \frac{1}{1 + \xrl} \\[5pt]
\xdisc{t}{t+2} = \xdisc{t}{t+1} \, \xdisc{t+1}{t+2} = \frac{1}{(1+\xrl)(1+\xrl[t+1])} \\[5pt]
\dots
\end{gathered}
$$

Recursive formula

$$
\xpvc = \xdisc{t}{t+1} \left[ \left( \xrepay + \xrl \right) + (1-\xrepay) \xpvc[t+1] \right]
$$



Easy to show that $\xpvc = 1$ no matter what


---

#### Present Value of Expected Cashflows 

Present value of expected cash flows from a static pool of unit size
(dropping the expectations operator)

$$
\begin{aligned}
\xpvx &= \xdiscxx{t}{t+1}  \left( \xrepay + \xrl \right) \ +\ \xdiscxx{t}{t+2} \left( 1 - \xrepay \right) \left( \xrepay + \xrl[t+1] \right) \cdots \\[5pt]
&+\  (1-\lambda) \, \xclr[t+1] \cdot 1\ +\ \xdiscxx{t}{t+1} \, (1-\lambda) \, \xclr[t+2] \cdot 1 + \cdots
\end{aligned}
$$

where the first row is the present value of cashflows associated with the
performing part of the loan portfolio whereas the second row is the present
values to be recovered on the nonperforming part of the portfolio (turning
nonperforming at the beginning of period $t+1$, period $t+2$, etc.)

The discount factors used in the $\xpvx$ calculations are given by

$$
\xdiscxx{t}{t+1} = \frac{1 - \xclr[t+1]}{1 + \xrl}, \qquad\qquad
\xdiscxx{t}{t+2} = \xdiscxx{t}{t+1} \, \xdiscxx{t+1}{t+2} = \frac{(1 - \xclr[t+1])(1 - \xclr[t+2])}{(1 + \xrl)(1+\xrl[t+1])},
\qquad\qquad \text{etc}\dots
$$

Recursive formula

$$
\xpvx = \xdiscxx{t}{t+1} \left[ \xrepay + \xrl + (1-\xrepay) \, \xpvx[t+1] \right] \ + (1-\ \lambda)\,\xclr[t+1]
$$



Easy to show that $\xpvx < 1$ as long as $\xlgd \, \xclr[t] > 0$

---

#### Steady-State Present Value of Expected Cash Flows 

Along a steady-state path, even if loan volumes are growing, the present
value of expected cash flows from a unit portfolio remains constant as long
as $\xrl$, $\xrepay$, $\xclr$, and $\xlgd$ remain constant

$$
\xpvx[\mathit{ss}] = \frac
{\left(1-\xclr[\xss]\right)\left(\xrepay+\xrl[\xss]\right) + \xlgd \, \xclr[\xss] }
{ 1 + \xrl[\mathit{ss}] - \left( 1 - \xclr[\mathit{ss}] \right) \left(1 - \xrepay \right) }
$$

---

#### Write-off Process 

Write off a certain proportion of the exiting buffer each period

$$
\xwoff = \xwoffdown \, \xlnwo
$$

* $\xwoffdown$ is a parameter

* $\xlnwo = \xlnw[t-1] + \xlgd\, \xclr \xlp[t-1]$ is the write-off
  buffer balance after adjustment for new information (new flows triggered
  by credit events)

---

## Bank Capital 

* Time evolution of bank capital
* Internal and external capital flows
* Components of period profit/loss

---

#### Time Evolution of Bank Capital 

$$
\xbk = \xbk[t-1] + \xpie + \xnewbk
$$

* $\xbk$ is bank capital (accounting definition)

* $\xpie$ is an internal flow of capital (profit or loss) recorded on the closing balance of the balance sheets at $t-1$ and credit events throughout $t$

* $\xnewbk$ is an external flow of capital throughout $t$ (dividends paid out or new equity issued)

---

#### Components of Period Profit/Loss (Internal Capital Flows) 

Assuming no exchange rate valuation, no portfolio segmentation

* Net interest income: interest income on loans and other net assets minus interest cost of non-equity liabilities

* Recoveries, i.e. cashflows from collections, repossession of collaterals, or resale of nonperforming loans

* Provisioning (new allowances created throughout $t$)

$$
\xpie = \xrl[t-1] \xlpo{t}{ } + \xrona\ \xona - \xrd[t-1] \xdo{t}{ } - + \xrec \, \xlnco \xnewall{t}{ }
$$

Components of period profit/loss:

$$
\begin{aligned}
\xrbk \cdot \xbk[t-1] &= \xrl[t-1] \left( \xlpo{t}{}
+ \xlnco[t]{} \right) - \xall^ {\Delta} + \xrona[t-1] \, \xona[t-1] -\xrd[t-1]\xdo{t}{}  
\end{aligned}
$$

```matlab
!for <1 : K> !do ...
    + rl_?{-1}*(lp0_? + lnc0_?) ...  % Interest income from loans
    - (a_? - a_?{-1} + woff_?) ...   % Provisioning
!end ...
+ rona{-1}*ona{-1}  ...              % Return on other (non-loan) assets
- rd{-1}*d0 ...                      % Interest expense on debt liabilities
```



---

#### External Capital Flows, Target Level of Capital 

Needed to induce well-behaved steady state of the model as a whole. We consider capital outflows (dividends) or inflows (capital injections). 

The bank decides about external capital flows in order to achieve desired capital-asset-ratio $\xcartar$, which provides the bank with a comfortable buffer $\xcarbfr$ over regulatory minimum $\xcarmin$:

$$
\xcartar = \xcarmin + \xcarbfr
$$

The $\xcar$ itself is defined based on the average risk weight $\xrw$:

$$
\xcar = \frac{\xbk}{\xrw \cdot L_t}
$$

We will assume that the risk weights follow AR(1) process with steady-state:

$$
\xrw = \rho_ {rw} \xrw[t-1] + (1-\rho_ {rw})\cdot \xrw[ss] + \varepsilon_ {rw,t}
$$

The bank optimizes to keep the actual $\xcar$ close to the target level. Initially, we will simplify the model by assuming that in all periods

$$
\xcar = \xcartar
$$

meaning that dividends or capital injections are used to keep $\xcar$ (and implicitly also $\xbk$) at the optimal level. 

This assumption will later be relaxed and we will introduce capital accumulation equation

$$
\xbk = \xbk[t-1]\cdot\Delta \xny^{ss}\cdot \xrbk\cdot\left(\frac{\xcar}{\xcartar}\right)^{-c}
$$
where the last term represents external capital flows.


---

## Portfolio Segmentation and Exchange Rate Valuation 

Consider total gross loans consisting of a number $K$ of segments( subportfolios, subclasses) with varying degrees of foreign exchange denomination

$$
\xl = \xl^ 1 + \cdots + \xl^ K = \sum_ {k=1}^ K \xl^ k
$$

For practical modeling:

* We only introduce an effective (nominal) exchange rate that would be sufficiently representative of movements on foreign currency denominated asset classes
  
* All balance sheet quantities will be expressed (reported, tracked) in *local currency units* independently of their currency of *denomination*

---

#### Parameterizing Foreign Currency Denomination 

For each loan segment, we define the degree of foreign exchange denomination
(exposure) by $\xsigma{k}\in[0,\,1]$:

* $\xsigma{k}=0$ means fully home currency denomination

* $\xsigma{k}=1$ means fully foreign currency denomination

* $0<\xsigma{k}<1$ means mixed currency denomination

The home-currency value of segment $k$ therefore needs to be adjusted
for exchange rate valuation using the following (segment specific) quantity

$$
\xj[t]^ k = \left(1-\xsigma{k}\right) 1 + \xsigma{k} \, \frac{\xe}{\xe[t-1]} 
= 1 + \xsigma{k} \, \left( \frac{\xe}{\xe[t-1]} - 1 \right)
$$

---

#### Time Evolution of Foreign Currency Exposed Segments 

Closing balance from previous time $t-1$ 

$$
\xlp[t-1]^{\xemphk}
$$

New time $t$: new information arrives **including the new level of the
exchange rate**, adjust the balance for new
information
$$
\xnewlnk{t}{\xemphk} = \color{red}{\xj^k} \ \xclr \ \xlp[t-1]^\xemphk \\[10pt]
\xlpo{t}{\xemphk}= \color{red}{\xj^{\xemphk}} \ \xlp[t-1]^\xemphk - \xnewlnk{t}{\xemphk}
$$

Period cash flows generated by the portfolio: paydown plus interest income

$$
\left( \xrepay[t-1]^ {\xemphk} + \xrl[t-1]^ {\xemphk}  \right) \xlpo{t}{\xemphk}
$$

Closing balance after paydown and inclusive of new lending

$$
\xlp^ {\xemphk}=(1-\xrepay[t-1]^ {\xemphk} ) \xlpo{t}{\xemphk} +
\xnewl{t}{\xemphk}
$$

-----

#### Open Net Foreign Position

Part of the non-equity liabilities is denominated in foreign currency:
$$
\xd = \xd^{\xlcy} + \xd^{\xfcy}
$$
The banks can have open net foreign positions, expressed as a share of capital:
$$
\xd^{\xfcy} = \sum_ {k=1}^ K  \xl^{k}\cdot \xsigma{k} + onfx_{t} \cdot \xbk
$$

------

#### Exchange Rate Valuation in Profit/Loss 

Components of Period Profit/Loss (Internal Capital Flows)

* Net interest income (interest income minus interest expense)

* Provisioning (new allowances created throughout $t$)

* **Exchange rate valuation** from open balance sheet positions

Components of period profit/loss with exchange rate valuation and loan segmentation:

$$
\begin{aligned}
\xrbk \cdot \xbk[t-1] &= \sum_ {k=1}^ K \Bigl[ \xrl[t-1]^ k \left( \xlpo{t}{k}
+ \xlnco[t]{k} \right) - \xall^ {\Delta, k} + \xl[t-1]^k(\xj^k-1) \Bigr] \\ & + \xrona[t-1]\, \xona[t-1] -\xrd[t-1]^{\xlcy}\xdo{t}{\xlcy}-\xrd[t-1]^ {\xfcy}\xdo{t}{\xfcy} 
- \xd[t-1]^{fcy}\left( \frac{\xe}{\xe[t-1]} - 1 \right)
\end{aligned}
$$

```
!for <1 : K> !do ...
    + rl_?{-1}*(lp0_? + lnc0_?) ...  % Interest income from loans
    - (a_? - a_?{-1} + woff_?) ...   % Provisioning
    + l_?{-1}*(j_? - 1) ...          % Exchange rate valuation on loans
!end ...
+ rona{-1}*ona{-1}  ...              % Return on other (non-loan) assets
- rd_lcy{-1}*d0_lcy ...              % Interest expense on LCY debt liabilities
- rd_fcy{-1}*d0_fcy ...              % Interest expense on FCY debt liabilities
- d_fcy{-1}*(e/e{-1}-1) ...          % Exchange rate valuation on liabilities
```


---

## Feedback Loops 

#### Capital Adequacy Risk Surcharge 

Negative shocks can push the the actual CAR $car_t$ below the optimal level
$car^{tar}$. If $car$ approaches regulatory minimum $car^{min}$, capital
shortfall triggers increase in capital adequacy risk surcharge $rx_t$. The
surcharge is added to the lending rates as the bank attempts to increase
profitability as well as reduce lending to shrink its balance sheet.

The risk surcharge is a non-linear function of the capital shortfall (distance to $\xcarmin$):

$$
\xrx = \underline{\xrx[]}
+ \left(\overline{\xrx[]} - \underline{\xrx[]}\right)
\left[ 1  + \exp - \frac{\xcar - \xcartar}{\sigma} \right] ^ { - \exp \nu }
$$


![rx_fuction](rx_fuction.png)



| Parameter       | Baseline value | Meaning                                                      |
| --------------- | -------------: | ------------------------------------------------------------ |
| $\sigma$        |              0 | Scale parameter: makes the curbe steeper/flatter             |
| $\nu$           |              0 | Shape parameter: makes the curve asymmetric, heavy left/heavy right |
| $\underline rx$ |              0 | Lower bound                                                  |
| $\overline rx$  |              4 | Upper bound                                                  |

The same non-linear function (with different parameterization) is used to link probability of default to macroeconomic conditions.

---


