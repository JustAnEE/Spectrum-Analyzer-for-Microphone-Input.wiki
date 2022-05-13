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

