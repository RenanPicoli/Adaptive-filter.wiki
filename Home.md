# Adaptive-filter
Developing adaptive filtering in GNU Octave and Matlab.

The algorithm is implemented inside a function adaptive_filter(), located in file adaptive_filter.m.
Its arguments are:
1. x: input signal
2. d: desired response, response of unknown filter to input x
3. tol: maximum admited value of relative difference between two consecutive filters |h(n+1)-h(n)| / |h(n)|

4. Pmax: input: número máximo -1 de coeficientes na porção feed forward
5. Qmax: input: número máximo de coeficientes na porção feedback
6. varargin: input: argumento opcional: valor fixo de step size

Its outputs are:
1. y: output: saí­da do FA para entrada x
2. w: output: filtro obtido
3. filters: output: filtros intermediários calculados
4. err: output: erros em cada amostra
5. step: output: step size em cada amostra
5. n: output: número de iterações usadas

You only need to run 'applied_in_music' in GNU-Octave or Matlab (but you need to change in code what is the music file).
I am using adaptive filtering to perform system identification, "guessing" what "unknown" filter u was applied to a known input x (from ogg file)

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
