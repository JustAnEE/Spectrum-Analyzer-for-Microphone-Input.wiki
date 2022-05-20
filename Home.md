# A Digital FFTW-based Real Time Spectrum Analyzer for Microphone Input Implemented in C++

## Introduction: What is a Spectrum? Why do we want to analyze it?

### 
A spectrum is a new lens through which to see a signal. A signal is typically some quantitative measurement: A signal could be measurements of voltage over time in a circuit, it could be measurements of pressure over time for audio, it could be pixels on a screen or in an image or it could even be measurements of current in neurons -- the types of information that can be classified as a signal are essentially boundless. The study of signals and how to analyze and modify them is called signal processing and this field is quite broad. Signals are typically quite dense in information in one basis, for example raw digital audio is typically stored in millions of samples and a 3.5 minute song at a standard 44.1kHz sampling rate corresponds to 9.261 million samples. The spectrum of an audio signal is a new basis to represent the signal which is typically quite sparse in comparison to the original domain of the signal (for audio the original domain would be time or sample-time). For example, the spectrum of a pure audio sine wave playing for 3.5 minutes would correspond to 9.261 million samples in the time domain, but only two (or potentially one) in its spectrum. 

A spectrum is typically understood to be the Fourier transform of a signal, or some modification to its Fourier transform. The Fourier transform allows us to take a signal defined over time and transform it to a new basis in frequency, or a signal defined over space and transform it to a new basis called k-space. Since this project deals with digital audio, we are concerned with the Fourier transform of a signal over digital time to obtain its new basis in frequency. Digitally, the Fourier transform is realized through the Discrete-Fourier-Transform (DFT) and the DFT in turn is typically realized through an algorithm called a Fast-Fourier-Transform (FFT). A FFT implements a DFT which has O(n^2) time complexity with O(nlog(n)) complexity and in this project we use the MIT developed Fastest-Fourier-Transform-in-the-West (FFTW) C++ library to implement the DFT. 

The DFT returns the spectrum, or more accurately the frequency content of the signal under analysis. The frequency content of a signal refers to the sinusoids of varying frequencies and amplitudes which can be synthesized to construct the signal. The magnitude of the DFT is typically what is referred to as the spectrum of the signal. A plot of this spectrum will show the component frequencies of the signal, and how present or strong that component frequency is in the signal. By viewing the spectrum one can unearth many properties about the signal which are otherwise not intuitive in the time domain -- such as exactly which frequencies are contributing to noise, which frequencies contribute most to the signal and many other properties can be intuited from the spectrum. 

The goal of this project is to implement a real time spectrum analyzer in C++, which takes in microphone data and displays the FFTW DFT spectrum in real time using an openGL based display and UI. 

## Basic Signal Flow Diagram for the Project
 
### 
The functionality of the project at a high level can be easily understood through a basic signal flow diagram, which illustrates how the data is moving between input and output. 

![signalflow](https://user-images.githubusercontent.com/59333964/168304272-fd806229-b589-4a01-87c2-0e44e65d80b4.png)

The data read in is unsigned 8 bit integers with values from 0-255 and this data is read in at 44100 samples per second. This data is stored into a buffer containing 4096 samples and the integers are cast to the GLfloat data type (this float is basically identical to a normal float data type). Before passing the buffer to the pre-processing functions, each value in the buffer is subtracted by 128. This subtraction is crucial as without this subtraction, the DFT will have a sizeable DC (0Hz) bin which could wash out lower frequencies in the spectrum. Consider the N point DFT acting on a sequence x:

![DFT](https://user-images.githubusercontent.com/59333964/168327539-7cdce83e-319d-4a81-9fe0-5c57864a6f6e.PNG)

$$
\begin{align}
X[k] &= \sum_{n=0}^{N-1} x[n] e^{-j2\pi k n/ N} \\
& = \text{bruh} 
\end{align} 
$$

Note that the 0th index of the DFT is the running sum of all samples fed to the DFT. Since the data being read in is unsigned, this would result in a large 0-index component of the DFT when physically the signal may have no 0Hz component -- the human voice for example should not have any significant spectral component at 0Hz. 

After this subtraction, the buffer may be further pre-processed with optional detrending or windowing functions. Detrending refers to the manual deletion of the 0th index of the DFT before passing the data to the DFT. Since the 0-th index of the DFT is the running sum over all of the samples, the detrending function will subtract this sum from the signal in order to remove the 0Hz component. This is often done since the DC component of a signal is often of little interest, and can make it difficult to observe other peaks in the spectrum. Windowing can be performed as well. Windowing is often done to combat a DFT phenomena known as spectral leakage. Spectral leakage occurs when a non-integer number of periods of the input signal are passed to the DFT and results in spectral content "bleeding" into other bins. Windowing forces signals to be periodic before taking the DFT and can greatly reduce spectral leakage. The windows implemented as of now are the Hamming, Blackman and Barlett windows. Note that for input data approximating or quite close to periodic phenomena should not be windowed. The last bit of pre-processing involves multiplying each element of the input data by (-1) to the power of the index of the data. This is a common trick when implementing the DFT, and the reason why it's done is because of how the FFT returns spectral information. 


