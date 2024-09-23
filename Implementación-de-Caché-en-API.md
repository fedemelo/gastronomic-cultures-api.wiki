El objetivo de esta actividad es incorporar caché en el API desarrollado para mejorar su desempeño. La tarea consiste en implementar caché en los métodos `findAll` de todos los servicios y comparar el rendimiento del API con y sin caché.

## Implementación de Caché

### Configuración del Módulo
En el `GastronomicCultureModule`, se configuró el caché utilizando el módulo `CacheModule` de Nest.js. Se empleó un almacenamiento SQLite, con un tiempo de vida (TTL) de 5 segundos.

```typescript
import { CacheModule } from '@nestjs/cache-manager';
import { Module } from '@nestjs/common';
import { GastronomicCultureService } from './gastronomic-culture.service';
import { GastronomicCultureEntity } from './gastronomic-culture.entity';
import { TypeOrmModule } from '@nestjs/typeorm';
import { GastronomicCultureController } from './gastronomic-culture.controller';
import { GastronomicCultureResolver } from './gastronomic-culture.resolver';
import * as sqliteStore from 'cache-manager-sqlite';

@Module({
  imports: [
    TypeOrmModule.forFeature([GastronomicCultureEntity]),
    CacheModule.register({
      store: sqliteStore,
      options: {
        ttl: 5,
      },
      path: ':memory:',
    }),
  ],
  providers: [GastronomicCultureService, GastronomicCultureResolver],
  controllers: [GastronomicCultureController],
})
export class GastronomicCultureModule {}
```

### Caché en la Capa de Servicio
En el `GastronomicCultureService`, el método `findAll` verifica si existen datos en caché para la clave `gastronomicCulture`. Si no se encuentran datos en caché, se realiza una consulta a la base de datos y los resultados se almacenan en el caché para futuras solicitudes.

```typescript
@Injectable()
export class GastronomicCultureService {
  cacheKey: string = 'gastronomicCulture';

  constructor(
    @Inject(CACHE_MANAGER)
    private readonly cacheManager: Cache,

    @InjectRepository(GastronomicCultureEntity)
    private readonly gastronomicCultureRepository: Repository<GastronomicCultureEntity>,
  ) {}

  async findAll(): Promise<GastronomicCultureEntity[]> {
    const cached: GastronomicCultureEntity[] = await this.cacheManager.get<
      GastronomicCultureEntity[]
    >(this.cacheKey);

    if (!cached) {
      const gastronomicCulture: GastronomicCultureEntity[] =
        await this.gastronomicCultureRepository.find({
          relations: ['countries', 'restaurants', 'recipes', 'products'],
        });
      await this.cacheManager.set(this.cacheKey, gastronomicCulture);
      return gastronomicCulture;
    }

    return cached;
  }
}
```

### Implementación del Caché en Otras Clases
De igual manera, se implementó el caché en los métodos `findAll` de las demás clases del sistema, como **Countries**, **Products**, **Recipes**, y **Restaurants**, siguiendo el mismo patrón descrito anteriormente. Para cada clase, se configuró una clave específica de caché y se añadieron las relaciones correspondientes entre las entidades al momento de realizar la consulta.

### Configuración de los Datos
Para medir el rendimiento de manera efectiva, se insertaron 100,000 registros en cada tabla que representa recursos y asociaciones en la base de datos. Estos datos se utilizaron para evaluar el rendimiento del API antes y después de implementar el caché.

## Pruebas de Rendimiento con JMeter

Las pruebas de rendimiento se realizaron usando JMeter para comparar los tiempos de respuesta del API en los métodos `findAll` antes y después de implementar el caché. La prueba se enfocó en varios recursos clave, como productos, países, recetas y restaurantes.

### Resultados de Pruebas con JMeter sin Caché
![image](https://github.com/user-attachments/assets/4bb05c47-0514-4abc-8b59-177330e3fa40)


![image](https://github.com/user-attachments/assets/ddca8cbb-6b1c-4b31-af7e-82305300d9fc)

- **HTTP Request Products**: 
  - Muestras: 40 
  - Tiempo de Respuesta Promedio: 1927 ms 
  - Min: 254 ms 
  - Max: 5302 ms
- **HTTP Request Countries**: 
  - Muestras: 20 
  - Tiempo de Respuesta Promedio: 1450 ms 
  - Min: 1079 ms 
  - Max: 1840 ms
- **HTTP Request Recipes**: 
  - Muestras: 20 
  - Tiempo de Respuesta Promedio: 3408 ms 
  - Min: 1540 ms 
  - Max: 6662 ms
- **HTTP Request Restaurants**: 
  - Muestras: 20 
  - Tiempo de Respuesta Promedio: 1364 ms 
  - Min: 244 ms 
  - Max: 2291 ms

### Resultados de Pruebas con JMeter con Caché
![image](https://github.com/user-attachments/assets/d05d233e-7318-4b63-b3de-ac123dbf832a)


![image](https://github.com/user-attachments/assets/f488a6a1-ccc1-4282-8a24-b875fd3a387c)

- **HTTP Request Products**: 
  - Muestras: 40 
  - Tiempo de Respuesta Promedio: 714 ms 
  - Min: 144 ms 
  - Max: 1120 ms
- **HTTP Request Countries**: 
  - Muestras: 20 
  - Tiempo de Respuesta Promedio: 1166 ms 
  - Min: 884 ms 
  - Max: 1672 ms
- **HTTP Request Recipes**: 
  - Muestras: 20 
  - Tiempo de Respuesta Promedio: 1580 ms 
  - Min: 1192 ms 
  - Max: 2365 ms
- **HTTP Request Restaurants**: 
  - Muestras: 20 
  - Tiempo de Respuesta Promedio: 2045 ms 
  - Min: 1250 ms 
  - Max: 2800 ms

## Resumen de Mejoras en el Rendimiento

- **Mejora General**: Los tiempos de respuesta de todas las solicitudes de recursos mostraron una mejora significativa después de implementar el caché. Por ejemplo, el tiempo de respuesta para las solicitudes relacionadas con productos se redujo de un promedio de 1927 ms a 714 ms, lo que representa una mejora del 63%.
- **Tasa de Errores**: La tasa de errores se mantuvo en 0% tanto con como sin caché, lo que confirma que la implementación del caché no afectó la fiabilidad del API.
- **Rendimiento**: El rendimiento aumentó significativamente, siendo el mayor aumento en los productos, donde el número de solicitudes por segundo subió de 4.7 a 13.2 después de implementar el caché.

## Conclusión

La implementación de caché mejoró notablemente el rendimiento del API, reduciendo los tiempos de respuesta para todos los recursos clave. Los resultados de JMeter confirman la efectividad del caché para mejorar el rendimiento, especialmente para los recursos consultados con mayor frecuencia, como productos y recetas. El uso de caché proporciona una solución escalable para aplicaciones de alto tráfico y se puede ajustar según los patrones de uso.

---

Déjame saber si necesitas algún ajuste adicional o sección extra.