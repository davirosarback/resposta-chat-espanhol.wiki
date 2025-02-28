#### Gravadores

### Modos de Red

- **Tarjeta de Red Única (Single NIC)**: La tarjeta de red actual funciona de manera independiente. Si la tarjeta de red se desconecta, el dispositivo quedará fuera de línea.  

- **Tolerancia a Fallos (Fault Tolerance)**: Dos tarjetas de red comparten una única dirección IP. Normalmente, solo una de ellas está activa. Cuando esta tarjeta falla, la otra comienza a funcionar automáticamente para garantizar la conexión a la red. El dispositivo se considera fuera de línea solo cuando ambas tarjetas de red están desconectadas.  

- **Balanceo de Carga (Load Balance)**: Dos tarjetas de red comparten una única dirección IP y operan simultáneamente para distribuir la carga de red de manera equilibrada. Si una de las tarjetas falla, la otra continuará funcionando normalmente. El dispositivo se considera fuera de línea solo cuando ambas tarjetas de red están desconectadas.  

Los dispositivos con un solo puerto Ethernet no admiten esta función.  

### **Miembro de NIC (NIC Member)**  
Cuando el modo de red esté configurado como **Tolerancia a Fallos** o **Balanceo de Carga**, es necesario marcar la opción para vincular las tarjetas de red.  
- Asegúrese de que al menos dos tarjetas de red estén instaladas.  
- Las tarjetas de red que utilizan diferentes puertos, como un puerto óptico y un puerto eléctrico, no pueden vincularse entre sí.  
- Después de vincular las tarjetas de red, es necesario reiniciar el dispositivo para que el cambio tenga efecto.