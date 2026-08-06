% Block 1

N = 40;
T = 0.5;
n = 10;

% Block 2

numCd = [-0.1084, -0.01202, 0.1708, 0.08469, -0.09198, -0.04313];
denCd = [1, -0.6528, -0.8377, 0.4495, 0.4709, -0.5820, 0.1521];
Cd = tf(numCd, denCd, T);

% Block 3

numP = [1.6188, -0.1575, -43.9425];
denP = [1, 0.1736, 27.9001, 0.0186, 0];
P = tf(numP, denP)
Pd = c2d(P, T, 'zoh')

% Block 4

G1 = feedback(Cd, Pd);
td = (0:N-1) * T;
rd = ones(N, 1);
[numG1, denG1] = tfdata(G1, 'v');
ud = filter(numG1, denG1, rd)

% Block 5

t = (0:N*n-1) * T/n;
u = repelem(ud, n)
y = lsim(P, u, t)

% Block 6

figure;
subplot(2,1,1);
stem(td, ud);
hold on;

subplot(2,1,2);
stairs(t, u);
hold on;
plot(td, ud);

figure;
plot(t, y);
hold on;
stem(td, ud);
