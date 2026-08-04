N = 40;  
T = 0.5; 
n = 10;  

numCd = [-0.1084, -0.01202, 0.1708, 0.08469, -0.09198, -0.04313];
denCd = [1, -0.6528, -0.8377, 0.4495, 0.4709, -0.5820, 0.1521];
Cd = tf(numCd, denCd, T); 

numP = [1.6188, -0.1575, -43.9425];
denP = [1, 0.1736, 27.9001, 0.0186, 0];
P = tf(numP, denP) 

Pd = c2d(P, T, 'zoh')

G1 = feedback(Cd, Pd);

td = (0:N-1) * T;  
rd = ones(N, 1); 
[numG1, denG1] = tfdata(G1, 'v');
ud = filter(numG1, denG1, rd)

t = (0:N*n-1) * T/n;  
u = repelem(ud, n)

y = lsim(P, u, t)

figure;

subplot(2,1,1);
stem(td, ud, 'bo', 'MarkerFaceColor', 'b'); 
hold on;
title('Discrete-Time Control Sequence u_d[k]');
xlabel('Time (s)');
ylabel('Control Input');
grid on;
legend('u_d (Discrete)');

subplot(2,1,2);
stairs(t, u, 'r', 'LineWidth', 1.5); 
hold on;
plot(td, ud, 'bo', 'MarkerFaceColor', 'b');
title('Continuous-Time Control Input u(t) After ZOH');
xlabel('Time (s)');
ylabel('Control Input');
grid on;
legend('u(t) After ZOH', 'u_d (Original)');

figure;
plot(t, y, 'g', 'LineWidth', 1.5);
hold on;
stem(td, ud, 'bo', 'MarkerFaceColor', 'b');
title('System Output y(t)');
xlabel('Time (s)');
ylabel('Output');
grid on;
legend('y(t) (Continuous Output)', 'u_d (Discrete Control)');
