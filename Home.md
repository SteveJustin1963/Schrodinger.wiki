Schrodinger equation can be used to model the behavior of electrons in a quantum computing device, allowing engineers to optimize its design and performance.
list the steps to do this
1. Develop a mathematical model of the quantum computing device, including the positions of electrons and other relevant factors.
2. Use the Schrodinger equation to solve for the energy state of the system.
3. Use the energy state to evaluate the behavior of the electrons in the device.
4. Optimize the design of the device to achieve the desired behavior.
5. Test the device to ensure it is performing as expected.

pseudo c code to do the above `s1.c`



## The Schrödinger equation 
is a mathematical equation that describes the evolution of a quantum mechanical system over time. It is used to model the behavior of particles at the atomic and subatomic level, such as electrons in an atom or molecule. The equation is named after physicist Erwin Schrödinger, who first proposed it in 1926. The solution to the Schrödinger equation gives the probability distribution of the possible positions and momenta of a particle, which is known as the wave function. The Schrödinger equation is a fundamental equation of quantum mechanics and is central to understanding the behavior of matter and energy at the atomic and subatomic level.

## A quantum mechanical system 
is a physical system that follows the principles of quantum mechanics. Quantum mechanics is a branch of physics that describes the behavior of matter and energy at the atomic and subatomic level. It differs from classical mechanics, which is the branch of physics that describes the behavior of macroscopic objects, such as cars and baseballs.

Quantum mechanical systems can include anything from individual particles, such as electrons and photons, to more complex systems like atoms, molecules, and even large-scale systems like superconductors. These systems are described using mathematical equations like the Schrödinger equation, which give the probability distribution of the possible positions and momenta of a particle.

Quantum mechanical systems exhibit behavior that is fundamentally different from classical systems. For example, the position and momentum of a particle cannot be known exactly at the same time, this is known as Heisenberg's uncertainty principle. Additionally, quantum mechanical systems can exist in multiple states or configurations simultaneously, this is known as superposition.

## Heisenberg's uncertainty principle 
is a fundamental concept in quantum mechanics that sets a limit on the precision with which certain properties of a particle, such as position and momentum, can be simultaneously known. The uncertainty principle was formulated by physicist Werner Heisenberg in 1927.

The uncertainty principle states that the more precisely the position of a particle is known, the less precisely its momentum can be known, and vice versa. This is often represented mathematically as:

ΔxΔp ≥ h/4π

Where Δx is the uncertainty in position, Δp is the uncertainty in momentum, and h is Planck's constant.

Heisenberg's uncertainty principle arises from the wave-like nature of matter and energy at the atomic and subatomic level. According to quantum mechanics, particles do not have definite positions and momenta until they are observed or measured. Thus, the act of measurement disturbs the system, introducing an inherent uncertainty in the position and momentum of the particle.

Heisenberg's uncertainty principle has a wide range of implications in physics, chemistry, and even in technology. It plays a role in the behavior of phenomena such as quantum tunneling and electron diffraction, and also in the development of technologies such as transistors and lasers.


 


## In this new research, 
[1] scientists have outlined a way to achieve more accurate measurements of microscopic objects using quantum computers. They have used the principles of quantum mechanics, specifically entanglement, to push beyond the limits of Heisenberg's uncertainty principle in certain circumstances. They have used quantum computers, which can precisely control the state of quantum objects, to create two identical quantum objects and entangle them. By measuring the entangled objects together, they have been able to determine their properties more precisely than if they were measured individually. This research could have a wide range of applications in fields such as biomedical sensing, laser ranging, and quantum communications. Additionally, the research suggests that different uncertainty principles may be necessary for different scenarios, depending on the physical setting considered.

The new process outlined in the research involves using quantum computers to create two identical quantum objects and entangle them. Entanglement is a phenomenon in quantum mechanics where the properties of two or more quantum objects become correlated. When two objects are entangled, they share a quantum state and their properties become dependent on one another.

The scientists in the research use quantum computers to prepare two identical quantum systems in an entangled state, this state is known as Bell state. Then, they perform measurements on both systems, simultaneously. By measuring the entangled objects together, they can determine their properties more precisely than if they were measured individually. This is possible because when two objects are entangled, measuring one object affects the other object, and the uncertainty of one property is reduced by the correlation between the two objects.

The researchers suggest that it's theoretically possible to entangle and measure three or more quantum systems to achieve even better precision, but this has not been experimentally demonstrated yet. They hope that with the improvement of quantum computers, it will be possible to do this in the future.

## A Bell state 
is a specific type of entangled state of two quantum systems. Bell states are named after physicist John Stewart Bell, who first introduced the concept of Bell states in 1964. They are often used in quantum information science and quantum communication applications.

Bell states are formed by taking two quantum systems, such as two qubits, and entangling them together. There are four possible Bell states, which are defined as follows:

The Bell state |Ψ⟩ = (|00⟩ + |11⟩)/√2 is called the "Bell (00)" or "Bell (++)" state.
The Bell state |Ψ⟩ = (|00⟩ - |11⟩)/√2 is called the "Bell (01)" or "Bell (+-)" state.
The Bell state |Ψ⟩ = (|01⟩ + |10⟩)/√2 is called the "Bell (10)" or "Bell (-+)" state.
The Bell state |Ψ⟩ = (|01⟩ - |10⟩)/√2 is called the "Bell (11)" or "Bell (--)" state.
Here |00⟩, |01⟩, |10⟩, and |11⟩ represent the states of the two qubits.

Bell states are known for their unique properties. For example, measurements on entangled Bell states cannot be predicted with certainty even if each particle is measured independently. This property is known as the "Bell's theorem" and is considered one of the most important results in quantum physics.

Bell states play a fundamental role in quantum communication and quantum computing, and they are used in many quantum information protocols such as quantum teleportation, quantum cryptography, and quantum dense coding.
 
## multi-parameter estimation
This new research focuses on developing techniques for achieving more accurate measurements of multiple properties of microscopic quantum objects, known as multi-parameter estimation. The scientists use quantum computers to create two identical quantum objects and entangle them, then they perform measurements on both systems simultaneously. By measuring the entangled objects together, they can determine their properties more accurately than if they were measured individually. This is known as quantum-enhanced single-parameter estimation and it's an established capability in multiple physical systems. However, for multi-parameter estimation, scientists need to use entangling resources at the measurement stage and this is not feasible in most practical scenarios.

The ultimate attainable limits in quantum multi-parameter estimation are set by the Holevo Cramér–Rao bound (Holevo bound) and it is not feasible to reach it as it requires a collective measurement on infinitely many copies of the quantum state. 
However, the scientists aim to develop techniques that will enable the Holevo bound to be approached, as multi-parameter estimation is fundamentally connected to the uncertainty principle and has many physically motivated applications, from quantum super-resolution to tracking chemical processes. Additionally, they argue that collective measurements offer an avenue to quantum-enhanced sensing even in the presence of large amounts of decoherence, unlike the use of entangled probe states.

The researchers have observed that the present approach to measuring many copies of a quantum state simultaneously is limited by the scalability of the available gate set, and it's difficult to implement an arbitrary optimal measurement. They suggest that there is a need for a more versatile and scalable approach to implementing collective measurements.

## multi-parameter estimation
Multi-parameter estimation refers to the process of determining multiple properties, or parameters, of a quantum mechanical system simultaneously. This is different from single-parameter estimation, which involves determining only one property of a system. Multi-parameter estimation is important in many fields, including quantum information science, quantum communications, and quantum metrology.

In order to perform multi-parameter estimation, it is necessary to use entangling resources at the measurement stage. This is because different properties of a quantum system are connected by uncertainty relations, and measuring one property can affect the other properties. Additionally, the ultimate precision of multi-parameter estimation is limited by the Holevo Cramér–Rao bound (Holevo bound), which states that the ultimate precision is determined by the quantum state of the system and the measurement scheme used.

Multi-parameter estimation has many practical applications, such as quantum super-resolution, simultaneous measurement of phase and phase diffusion, and tracking chemical processes.

## Holevo Cramér–Rao bound (Holevo bound)
It is important to develop techniques that can approach the Holevo bound, as this will enable more accurate measurements of multiple properties of quantum systems. However, it is not easy to reach the Holevo bound in practice as it requires a collective measurement on infinitely many copies of the quantum state

## theoretically optimal collective measurement circuits 
on superconducting and trapped-ion platforms. scientists have designed and implemented the use quantum computers to entangle two identical quantum objects, then they perform measurements on both systems simultaneously. By measuring the entangled objects together, they can determine their properties more accurately than if they were measured individually.

The scientists use superconducting and trapped-ion platforms to avoid some of the issues that current optical systems suffer from, such as limited scalability, and difficulty in implementing an arbitrary optimal measurement. They use recently developed error mitigation techniques to estimate qubit rotations with a greater precision than what is allowed by separable measurements on individual qubits.

They have achieved several results in this work:
- They have demonstrated both optimal single- and two-copy collective measurements reaching the theoretical limits, and also implemented a three-copy collective measurement as a first step towards surpassing two-copy measurements. However, due to the circuit complexity, this measurement performs worse than single-copy measurements.
- They have investigated the connection between collective measurements and the uncertainty principle. Using two-copy collective measurements, they have experimentally violated a metrological bound based on known, but restrictive uncertainty relations.
- They have compared the metrological performance of quantum processors from different platforms, providing an indication of how future quantum metrology networks may look.

## saturate the Nagaoka bound, 
which sets an upper limit on the precision attainable with separable measurements. They consider a probe state |ψ⟩=|0⟩ that experiences small rotations, θx and θy, about the x and y axes of the Bloch sphere, respectively, before getting decohered. For small rotations, the state becomes ρ1≈(1−ϵ)|0⟩⟨0|+ϵ/2𝟙, where ϵ is the decoherence strength.

The Nagaoka bound states that the sum of variances in the estimates of θx and θy, vx+vy, should be greater than or equal to 4(1−ϵ)^2, when the probe states are measured one by one. This is known as single-copy measurements.

The two-copy Nagaoka bound states that vx+vy should be greater than or equal to 4−2ϵ+ϵ^2/2(1−ϵ)^2, when a collective measurement can be performed on two copies of the probe, which are entangled during the measurement. These measurements are referred to as two-copy measurements.

The Holevo bound is the ultimate limit and it states that vx+vy should be greater than or equal to 4−2ϵ(1−ϵ)^2, when it is possible to perform a collective measurement on infinitely many copies of the probe state. The hierarchy between the bounds is H≤2N2≤N1, with equality only for ϵ=0 or 1.

## Experimental implementation of optimal collective measurements using quantum computers.
![image](https://user-images.githubusercontent.com/58069246/213137574-188428b9-613a-4a5b-a1f2-fb76442db61d.png)

Probe states are sent to the quantum computers (QCs) individually for the single-copy measurement (a) and in pairs for the two-copy measurement (b). The qubit probes experience rotations, θx and θy, about the x and y axes of the Bloch sphere (c) before undergoing decoherence that has the effect of shrinking the Bloch vector (d). This rotation can be thought of as being caused by an external magnetic field that we wish to sense. The QCs then implement quantum circuits corresponding to the optimal single-copy (e) and two-copy (f) measurements. Two optimal single-copy circuits are shown, one for estimating θx and one for θy. Finally, error mitigation is used to improve the accuracy of the estimated angle. We create a model (green line) for how the noisy estimate of θ, θ^noisy (black dots), is related to the true value (red line). The model is then used to correct θ^noisy to produce the final estimate θ^. Sample data from the F-IBM QS1 device downsampled by a factor of three are shown. Error bars are smaller than the markers.

This figure illustrates the process of measuring small rotations of a qubit probe in a quantum computer.

In the single-copy measurement (a), the probe states are sent to the quantum computers (QC) individually. In the two-copy measurement (b), the probe states are sent in pairs.

In both cases, the qubit probes experience rotations, θx and θy, about the x and y axes of the Bloch sphere (c) before undergoing decoherence that has the effect of shrinking the Bloch vector (d). This rotation can be thought of as being caused by an external magnetic field that the researchers wish to sense.

The QCs then implement quantum circuits corresponding to the optimal single-copy (e) and two-copy (f) measurements. Two optimal single-copy circuits are shown, one for estimating θx and one for θy.

Finally, error mitigation is used to improve the accuracy of the estimated angle. The researchers create a model for how the noisy estimate of θ, θ^noisy, is related to the true value. The model is then used to correct θ^noisy to produce the final estimate θ^. In the figure, sample data from the F-IBM QS1 device downsampled by a factor of three are shown, and error bars are smaller than the markers.

The implication of this process is that it can be used to achieve higher accuracy in estimating an external magnetic field than with traditional methods. By using quantum computers and advanced error mitigation techniques, it is possible to approach the theoretical Holevo bound with fewer copies of the probe state. This could have a range of applications, such as navigation and medical imaging.

![image](https://user-images.githubusercontent.com/58069246/213138887-bcae1a28-e326-414b-87a0-1dda7d57b753.png)

The figures shows how to demonstrate the experimental results of the research on quantum-enhanced multi-parameter estimation.

In all figures, the dashed pink, purple, and green lines correspond to the single-copy Nagaoka, two-copy Nagaoka, and Holevo bounds, respectively. These bounds set the upper limit on the precision that can be attained with separable measurements. The orange-shaded region corresponds to the mean squared error (m.s.e.) attainable with separable measurements. m.s.e. values below the dashed green line are forbidden by quantum mechanics.

The figures show the results of single-copy and two-copy estimates of θx and θy, with and without error mitigation, as well as the corresponding m.s.e. values. They also show the optimal single-, two- and three-copy measurements at different decoherence strengths, ϵ, and compare the precision obtained experimentally to the theoretical limits.

measuring small rotations of a qubit probe state. The Nagaoka bound sets an upper limit on this precision, and the study uses superconducting and trapped-ion quantum processors to test experimental implementations of theoretically optimal quantum circuits. Both single-copy and two-copy measurements were used, and the results showed that two-copy measurements achieved a precision beyond what is possible classically over a range of angles. Error mitigation techniques were also found to improve the accuracy of the estimated angle. The study also looked at the relationship between collective measurements and the uncertainty principle, and compared the performance of different quantum processors.


 experimental implementation of theoretically optimal quantum circuits that saturate the Nagaoka bound, which sets an upper limit on the precision attainable with separable measurements. The study uses a qubit probe state that experiences small rotations about the x and y axes of the Bloch sphere before undergoing decoherence. The goal is to estimate these rotations as accurately as possible using quantum computers. The study uses superconducting and trapped-ion quantum processors, and implements both single-copy and two-copy measurements. The results show that the two-copy measurements achieve a precision beyond what is classically possible over a range of angles, and that error mitigation can improve the accuracy of the estimated angle. Additionally, the study investigates the connection between collective measurements and the uncertainty principle, and compares the metrological performance of different quantum processors.

The work presented in this paper has opened up a number of new avenues for future investigation. By demonstrating the use of collective measurements for quantum multi-parameter estimation, we have provided a new method for achieving precision that cannot be attained classically using the same resources. This could prove beneficial in a range of scenarios, particularly when there is an intrinsic restriction on resources. Furthermore, it may be possible to use error mitigation for quantum metrology, allowing us to fully utilize quantum resources to benefit from both entangled probe states and collective measurements. It would also be pertinent to study further how gate error rates and circuit complexity need to scale to successfully implement many-copy collective measurements. Additionally, the connection between collective measurements and the uncertainty principle could be further explored, leading to the development of tighter uncertainty relations that hold true for any measurement type. Finally, the ideal extension of our work is to demonstrate optimal collective measurements in a practical setting, bringing this closer to a reality.

we explain our use of terminology regarding ‘entangling’ and ‘collective’ measurements. A collective measurement is defined as a measurement that acts on multiple copies of the same quantum state simultaneously. This means that an m-copy collective measurement will simultaneously measure m copies of the same state, whereas a ‘single-copy’ measurement, or ‘separable’ measurement, will measure the quantum states individually. The quantum states themselves may consist of an arbitrary number of possibly entangled modes. On the other hand, when we refer to ‘entangling’ measurements, we mean measurements capable of creating entanglement between multiple copies of the quantum state, or alternatively, in an entangled multi-copy basis.

It is important to note that there are various concepts which may be confused with our definition of a collective measurement. For example, in ref. 53 a quantum state with 26 entangled modes (ions) was used. In our terminology, measuring the 26 ions simultaneously is a separable measurement, because only a single copy of the quantum state was used and consequently no entanglement between copies was possible. However, in principle, the (0,2) and (1,2) schemes in ref. 53


JenQuant is a fully universal single qubit quantum computer developed by Jena that uses a single photon emitting colour centre in the two-dimensional material hexagonal boron nitride (hBN) as its qubit. The qubit is excited optically and coupled to a hemispherical microcavity, which enhances the emission and reduces multi-photon probability. The single-copy POVMs are implemented by a combination of motorized QWP, half-wave plate and QWP, which can perform any arbitrary unitary rotation. The input states |0⟩, |1⟩, and |ψθ⟩ are set by motorized polarization optics and the projection onto the computational basis is done by polarizing beam splitter. The photons are then detected by two single photon detectors. To perform multi-qubit operations, JenQuant requires a controlled NOT gate, which would require indistinguishable single photons, which can be achieved by a narrower resonator linewidth <124 MHz. JenQuant does not require any error mitigation due to its long-term stability.

In order to obtain accurate estimates of unknown angles θx and θy, the F-IBM QS1 device uses a process called Clifford data regression error mitigation. This process involves constructing a model for how a noisy expectation value predicted by a quantum processor is related to the true expectation value. This model is used to estimate some unknown angle θ. The model is constructed by using 30 known θ values in the range θ ∈ [−0.2, 0.2] rad to determine a value for the model coefficient cx(y). This model is then used to estimate the unknown angle θ 400 times. For each estimation, the results of 512 repetitions of the experiment are averaged for the single-copy circuits and for the two-copy circuit, and 341 repetitions are averaged for the three-copy circuit. The average mean-squared error (m.s.e.) over all 400 runs is used as the figure of merit.

For the two-copy measurements in Fig. 3 with vx ≠ vy, a slightly different error mitigation process was used. At the time these particular data were being taken, it was not possible to recalibrate in between estimating the unknown angle. Hence, the calibration step was only performed once, immediately before estimating the unknown angle. To increase the utility of the error mitigation in this case, 30 known angles in the range θ ∈ [−0.05, 0.05] rad were used instead.

## Clifford data regression error mitigation 
is a technique used to reduce the effects of errors in data regression models. It is based on the Clifford algebra, which is a generalization of vectors, vectors and matrices. It works by introducing a set of additional variables into the regression model, which are then adjusted to account for errors in the data. This adjustment helps the model to better predict the relationship between the dependent and independent variables. It is particularly useful for data sets with a lot of noise and outliers.

Let X be the set of independent variables and Y be the dependent variable. Let A be a matrix of the coefficients used to fit the data.

Clifford data regression error mitigation involves the following steps:

1. Introduce additional variables V to the model: Y = A*V
2. Calculate the residuals of the model: r = Y - A*V
3. Calculate a metric of the residuals, such as the sum of squares: SSE = ∑rᵢ²
4. Use an optimization algorithm to adjust the coefficients A and the additional variables V to minimize the SSE.

This technique can help to reduce the effects of errors in data regression models by introducing additional variables and adjusting them to account for the errors.




## Ref
- [1] https://theconversation.com/physicists-have-used-entanglement-to-stretch-the-uncertainty-principle-improving-quantum-measurements-197712
- https://github.com/SteveJustin1963/tec-BOOKS/blob/master/QC/intro%20Quantum%20Computing%20Kaye%20Laflamme%20Mosca%202007.pdf
