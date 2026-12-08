# EXP 3B: IIR-CHEBYSHEV-FITER-DESIGN

## AIM: 

 To design an IIR Chebyshev filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
~~~
clc;
clear;
clf();

// CHEBYSHEV TYPE-I DIGITAL IIR LOW PASS FILTER
// BILINEAR TRANSFORMATION

T = 1;

// INPUT
Ap = input("Enter passband ripple Ap (dB): ");
As = input("Enter stopband attenuation As (dB): ");
Wp = input("Enter digital passband frequency Wp (rad/sample): ");
Ws = input("Enter digital stopband frequency Ws (rad/sample): ");

// PREWARPING
Omega_p = (2/T)*tan(Wp/2);
Omega_s = (2/T)*tan(Ws/2);

disp("PREWARPED FREQUENCIES");
disp(Omega_p);
disp(Omega_s);

// CHEBYSHEV PARAMETERS
epsilon = sqrt(10^(Ap/10)-1);

N_real = acosh(sqrt((10^(As/10)-1)/(10^(Ap/10)-1))) / acosh(Omega_s/Omega_p);

N = ceil(N_real);

disp("Calculated filter order");
disp(N_real);

disp("Required filter order");
disp(N);

disp("Epsilon");
disp(epsilon);

// ANALOG POLES
mu = asinh(1/epsilon)/N;
p = [];

for k = 1:N
    theta = %pi*(2*k-1)/(2*N);
    sigma = -sinh(mu)*sin(theta);
    omega = cosh(mu)*cos(theta);
    p = [p, Omega_p*(sigma + %i*omega)];
end

disp("ANALOG POLES");
disp(p);

// BILINEAR TRANSFORMATION
z_poles = [];

for k = 1:N
    pk = p(k);
    zk = (1+pk*T/2)/(1-pk*T/2);
    z_poles = [z_poles, zk];
end

// DIGITAL ZEROS
z_zeros = -ones(1,N);

// TRANSFER FUNCTION
num = poly(z_zeros,"z","roots");
den = poly(z_poles,"z","roots");

// NORMALIZE GAIN
gain = horner(den,1)/horner(num,1);
num = gain*num;

// DISPLAY
disp("DIGITAL TRANSFER FUNCTION");

disp("Numerator B(z)");
disp(real(coeff(num)));

disp("Denominator A(z)");
disp(real(coeff(den)));

// FREQUENCY RESPONSE
w = linspace(0,%pi,1000);
H = zeros(1,1000);

for i = 1:1000
    zz = exp(%i*w(i));
    H(i) = horner(num,zz)/horner(den,zz);
end

// MAGNITUDE RESPONSE
HdB = 20*log10(abs(H)+1d-12);

// OUTPUT GRAPH
scf(1);
clf();

plot2d(w,HdB);

xlabel("Digital Frequency (rad/sample)");
ylabel("Magnitude (dB)");
title("Chebyshev Type-I Digital IIR Low Pass Filter");

xgrid();

~~~
## PROGRAM (HPF): 
~~~
clc;
clear;
clf();

// CHEBYSHEV TYPE-I DIGITAL IIR LOW PASS FILTER
// BILINEAR TRANSFORMATION

T = 1;

// INPUT
Ap = input("Enter passband ripple Ap (dB): ");
As = input("Enter stopband attenuation As (dB): ");
Wp = input("Enter digital passband frequency Wp (rad/sample): ");
Ws = input("Enter digital stopband frequency Ws (rad/sample): ");

// PREWARPING
Omega_p = (2/T)*tan(Wp/2);
Omega_s = (2/T)*tan(Ws/2);

disp("PREWARPED FREQUENCIES");
disp(Omega_p);
disp(Omega_s);

// CHEBYSHEV PARAMETERS
epsilon = sqrt(10^(Ap/10)-1);

N_real = acosh(sqrt((10^(As/10)-1)/(10^(Ap/10)-1))) / acosh(Omega_s/Omega_p);

N = ceil(N_real);

disp("Calculated filter order");
disp(N_real);

disp("Required filter order");
disp(N);

disp("Epsilon");
disp(epsilon);

// ANALOG POLES
mu = asinh(1/epsilon)/N;
p = [];

for k = 1:N
    theta = %pi*(2*k-1)/(2*N);
    sigma = -sinh(mu)*sin(theta);
    omega = cosh(mu)*cos(theta);
    p = [p, Omega_p*(sigma + %i*omega)];
end

disp("ANALOG POLES");
disp(p);

// BILINEAR TRANSFORMATION
z_poles = [];

for k = 1:N
    pk = p(k);
    zk = (1+pk*T/2)/(1-pk*T/2);
    z_poles = [z_poles, zk];
end

// DIGITAL ZEROS
z_zeros = -ones(1,N);

// TRANSFER FUNCTION
num = poly(z_zeros,"z","roots");
den = poly(z_poles,"z","roots");

// NORMALIZE GAIN
gain = horner(den,1)/horner(num,1);
num = gain*num;

// DISPLAY
disp("DIGITAL TRANSFER FUNCTION");

disp("Numerator B(z)");
disp(real(coeff(num)));

disp("Denominator A(z)");
disp(real(coeff(den)));

// FREQUENCY RESPONSE
w = linspace(0,%pi,1000);
H = zeros(1,1000);

for i = 1:1000
    zz = exp(%i*w(i));
    H(i) = horner(num,zz)/horner(den,zz);
end

// MAGNITUDE RESPONSE
HdB = 20*log10(abs(H)+1d-12);

// OUTPUT GRAPH
scf(1);
clf();

plot2d(w,HdB);

xlabel("Digital Frequency (rad/sample)");
ylabel("Magnitude (dB)");
title("Chebyshev Type-I Digital IIR Low Pass Filter");

xgrid();
~~~
## PROGRAM (BPF):
~~~
clc;
clear;
clf();

// CHEBYSHEV TYPE-I DIGITAL IIR LOW PASS FILTER
// BILINEAR TRANSFORMATION

T = 1;

// INPUT
Ap = input("Enter passband ripple Ap (dB): ");
As = input("Enter stopband attenuation As (dB): ");
Wp = input("Enter digital passband frequency Wp (rad/sample): ");
Ws = input("Enter digital stopband frequency Ws (rad/sample): ");

// PREWARPING
Omega_p = (2/T)*tan(Wp/2);
Omega_s = (2/T)*tan(Ws/2);

disp("PREWARPED FREQUENCIES");
disp(Omega_p);
disp(Omega_s);

// CHEBYSHEV PARAMETERS
epsilon = sqrt(10^(Ap/10)-1);

N_real = acosh(sqrt((10^(As/10)-1)/(10^(Ap/10)-1))) / acosh(Omega_s/Omega_p);

N = ceil(N_real);

disp("Calculated filter order");
disp(N_real);

disp("Required filter order");
disp(N);

disp("Epsilon");
disp(epsilon);

// ANALOG POLES
mu = asinh(1/epsilon)/N;
p = [];

for k = 1:N
    theta = %pi*(2*k-1)/(2*N);
    sigma = -sinh(mu)*sin(theta);
    omega = cosh(mu)*cos(theta);
    p = [p, Omega_p*(sigma + %i*omega)];
end

disp("ANALOG POLES");
disp(p);

// BILINEAR TRANSFORMATION
z_poles = [];

for k = 1:N
    pk = p(k);
    zk = (1+pk*T/2)/(1-pk*T/2);
    z_poles = [z_poles, zk];
end

// DIGITAL ZEROS
z_zeros = -ones(1,N);

// TRANSFER FUNCTION
num = poly(z_zeros,"z","roots");
den = poly(z_poles,"z","roots");

// NORMALIZE GAIN
gain = horner(den,1)/horner(num,1);
num = gain*num;

// DISPLAY
disp("DIGITAL TRANSFER FUNCTION");

disp("Numerator B(z)");
disp(real(coeff(num)));

disp("Denominator A(z)");
disp(real(coeff(den)));

// FREQUENCY RESPONSE
w = linspace(0,%pi,1000);
H = zeros(1,1000);

for i = 1:1000
    zz = exp(%i*w(i));
    H(i) = horner(num,zz)/horner(den,zz);
end

// MAGNITUDE RESPONSE
HdB = 20*log10(abs(H)+1d-12);

// OUTPUT GRAPH
scf(1);
clf();

plot2d(w,HdB);

xlabel("Digital Frequency (rad/sample)");
ylabel("Magnitude (dB)");
title("Chebyshev Type-I Digital IIR Low Pass Filter");

xgrid();
~~~

## PROGRAM (BSF): 
~~~
clc;
clear;
clf();

// CHEBYSHEV TYPE-I DIGITAL IIR BAND STOP FILTER
// BILINEAR TRANSFORMATION

T = 1;

// INPUT
Ap = input("Enter passband ripple Ap (dB): ");
As = input("Enter stopband attenuation As (dB): ");

Wp1 = input("Enter lower passband frequency Wp1: ");
Wp2 = input("Enter upper passband frequency Wp2: ");

Ws1 = input("Enter lower stopband frequency Ws1: ");
Ws2 = input("Enter upper stopband frequency Ws2: ");

// INPUT CHECK
if Ap <= 0 then
    error("Ap must be greater than zero");
end

if As <= Ap then
    error("As must be greater than Ap");
end

if Wp1 <= 0 | Wp1 >= Ws1 | Ws1 >= Ws2 | Ws2 >= Wp2 | Wp2 >= %pi then
    error("Invalid frequency values");
end

// PREWARPING
Omega_p1 = (2/T)*tan(Wp1/2);
Omega_p2 = (2/T)*tan(Wp2/2);

Omega_s1 = (2/T)*tan(Ws1/2);
Omega_s2 = (2/T)*tan(Ws2/2);

disp("PREWARPED FREQUENCIES");
disp(Omega_p1);
disp(Omega_p2);
disp(Omega_s1);
disp(Omega_s2);

// BAND STOP PARAMETERS
B = Omega_p2-Omega_p1;
Omega_0 = sqrt(Omega_p1*Omega_p2);

Omega_LS1 = abs((B*Omega_s1)/(Omega_0^2-Omega_s1^2));
Omega_LS2 = abs((B*Omega_s2)/(Omega_0^2-Omega_s2^2));

Omega_LS = min([Omega_LS1 Omega_LS2]);

if Omega_LS <= 1 then
    error("Invalid equivalent stopband frequency");
end

// CHEBYSHEV ORDER
epsilon = sqrt(10^(Ap/10)-1);

N_real = acosh(sqrt((10^(As/10)-1)/(10^(Ap/10)-1))) / acosh(Omega_LS);

N = ceil(N_real);

disp("FILTER PARAMETERS");
disp(B);
disp(Omega_0);
disp(Omega_LS);

disp("Calculated filter order");
disp(N_real);

disp("Required filter order");
disp(N);

disp("Digital band stop order");
disp(2*N);

disp("Epsilon");
disp(epsilon);

// NORMALIZED CHEBYSHEV POLES
mu = asinh(1/epsilon)/N;

p = [];

for k = 1:N
    theta = %pi*(2*k-1)/(2*N);

    sigma = -sinh(mu)*sin(theta);
    omega = cosh(mu)*cos(theta);

    pk = sigma + %i*omega;

    p = [p pk];
end

// BAND STOP TRANSFORMATION
p_bs = [];

for k = 1:N
    pk = p(k);

    A = pk;
    BB = -B;
    C = pk*Omega_0^2;

    root1 = (-BB+sqrt(BB^2-4*A*C))/(2*A);
    root2 = (-BB-sqrt(BB^2-4*A*C))/(2*A);

    p_bs = [p_bs root1 root2];
end

N2 = length(p_bs);

// BILINEAR TRANSFORMATION
z_poles = [];

for k = 1:N2
    zk = (1+p_bs(k)*T/2)/(1-p_bs(k)*T/2);

    z_poles = [z_poles zk];
end

// DIGITAL ZEROS
z_zeros = [];

for k = 1:N
    zk1 = (1+(%i*Omega_0)*T/2)/(1-(%i*Omega_0)*T/2);
    zk2 = (1-(%i*Omega_0)*T/2)/(1+(%i*Omega_0)*T/2);

    z_zeros = [z_zeros zk1 zk2];
end

// TRANSFER FUNCTION
num = poly(z_zeros,"z","roots");
den = poly(z_poles,"z","roots");

// NORMALIZE DC GAIN
gain = horner(den,1)/horner(num,1);
num = gain*num;

// COEFFICIENTS
b = real(coeff(num));
a = real(coeff(den));

b = b/a(1);
a = a/a(1);

// DISPLAY
disp("DIGITAL BAND STOP FILTER");

disp("Numerator coefficients:");
disp(b);

disp("Denominator coefficients:");
disp(a);

// FREQUENCY RESPONSE
w = linspace(0,%pi,1500);

H = zeros(1,1500);

for i = 1:1500
    zz = exp(%i*w(i));

    H(i) = horner(num,zz)/horner(den,zz);
end

// MAGNITUDE RESPONSE
HdB = 20*log10(abs(H)+1d-12);

// GRAPH
scf(1);
clf();

plot2d(w,HdB);

xlabel("Digital Frequency (rad/sample)");
ylabel("Magnitude (dB)");

title("Chebyshev Type-I Digital IIR Band Stop Filter");

xgrid();
~~~


## OUTPUT (LPF) : 

<img width="1466" height="740" alt="Screenshot 2026-12-08 191005" src="https://github.com/user-attachments/assets/f7c4e4ef-fba7-4e0d-8fd4-3aad45edada2" />

## OUTPUT (HPF) : 
<img width="1408" height="717" alt="Screenshot 2026-12-08 191434" src="https://github.com/user-attachments/assets/c93fa3e7-f6c6-4c04-bd76-1510dbe42682" />

## OUTPUT (BPF) : 

<img width="1292" height="847" alt="Screenshot 2026-12-08 191833" src="https://github.com/user-attachments/assets/caf39108-e0fb-43f0-9422-f1370aa517f7" />

## OUTPUT (BSF) : 

<img width="1421" height="881" alt="Screenshot 2026-12-08 192635" src="https://github.com/user-attachments/assets/47e9c56e-9323-4972-8259-b7d9264ba576" />

## RESULT: 
Thus the chebyshev filter was designed using scilab.
