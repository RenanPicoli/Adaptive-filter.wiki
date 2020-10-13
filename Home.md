# Adaptive-filter
Developing adaptive filtering for system identification in GNU Octave and Matlab.

The algorithm is implemented inside a function adaptive_filter(), located in file adaptive_filter.m .
Its arguments are:

1. x: input signal
2. d: desired response, response of unknown filter to input x
3. tol: maximum admited value of relative difference between two consecutive filters, |h(n+1)-h(n)| / |h(n)|

These inputs are available only in octave_IIR_filter (identification of IIR systems):

4. Pmax: Pmax+1 is the maximum number of feed forward coefficients (a_0,...a_P)
5. Qmax: Qmax is the maximum number of feedback coefficients (b_1,...,b_Q)
6. step size: (optional) you can specify a constant value for step size

This input is available only in octave and master branch:

7. N: maximum number of coefficients of calculated FIR filter (equivalent to Pmax+1 of octave_IIR_filter)

Its outputs are:
1. y: response of the final filter to input x
2. w: final filter
3. filters: intermediary filters calculated
4. err: errors in each iteration: d(i)-y(i), where y(i) is an approximation of the response of the i-th filter to x(i)
5. n: number of iterations performed

This output is available only in octave_IIR_filter branch:
6. step: step size used for each iteration

You can run an example by executing 'applied_in_music' in GNU-Octave or Matlab (but you need to change in code what is the music file).
It uses adaptive filtering to perform system identification, "guessing" what "unknown" filter u was applied to a known input x (from ogg file)

Currently, there are 3 branches:

* master: FIR filter identification, written for Matlab, uses NLMS method (see https://en.wikipedia.org/wiki/Least_mean_squares_filter#Normalized_least_mean_squares_filter_(NLMS) )

* octave: FIR filter identification, written for Octave, laso uses NLMS method (see https://en.wikipedia.org/wiki/Least_mean_squares_filter#Normalized_least_mean_squares_filter_(NLMS) )

<img src="https://user-images.githubusercontent.com/19754679/95883211-0d34ac80-0d51-11eb-81f6-ee26d30cb6cd.png" title="1st coefficient @octave" width="420">

<img src="https://user-images.githubusercontent.com/19754679/95883215-0e65d980-0d51-11eb-80e9-315dacefb32a.png" title="error dB @octave" width="420">

* octave_IIR_filter: IIR filter identification, written for Octave. IIR identification is not a simple extension of FIR identification (the problem does not have a single solution). It implements a Full gradient IIR LMS algorithm, which results in a approximation of the system. Results are much better when you already know the system's number of poles and number of zeroes.

Below we have a comparison between two strategies:

1. constant step size
2. variable step size (one half  of squared norm of the vector of previous inputs and previous outputs).

<img src="https://user-images.githubusercontent.com/19754679/95886491-07d96100-0d55-11eb-9d16-a2e072018a76.png" title="comparison" width="800">
<img src="https://user-images.githubusercontent.com/19754679/95886488-060f9d80-0d55-11eb-966d-e144329120fe.png" title="v" width="420">
<img src="https://user-images.githubusercontent.com/19754679/95886490-07d96100-0d55-11eb-822c-a56f7955f1ea.png" title="2nd coefficient" width="420">
<img src="https://user-images.githubusercontent.com/19754679/95886494-090a8e00-0d55-11eb-86aa-e258d4981e66.png" title="error dB" width="600" height="400">
