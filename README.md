N = 40;  
T = 0.5; 
n = 10;  

numCd = [X, X, X, X, X, X];
denCd = [X, X, X, X, X, X];
Cd = tf(numCd, denCd, T); 

numP = [X, X, X];
denP = [X, X, X, X, X];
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
