import React, { useState, useEffect } from 'react';
import { StyleSheet, View, Text, Alert, TouchableOpacity, ScrollView } from 'react-native';
import MapView, { Marker, Circle } from 'react-native-maps';
import * as Location from 'expo-location';

// ============================================
// DATOS: CRUCES PELIGROSOS
// ============================================
const CRUCES_PELIGROSOS = [
  {
    id: 1,
    latitude: -34.9011,
    longitude: -56.1645,
    title: "18 de Julio y Yi",
    description: "Cruce muy transitado - 12 accidentes en 2024",
    riesgo: "alto",
    tipo: "cruce",
  },
  {
    id: 2,
    latitude: -34.9089,
    longitude: -56.1872,
    title: "Bvar. Artigas y Propios",
    description: "Historial grave - 15 accidentes en 2024",
    riesgo: "alto",
    tipo: "cruce",
  },
  {
    id: 3,
    latitude: -34.9156,
    longitude: -56.1734,
    title: "Rondeau y Acevedo Díaz",
    description: "Sin semáforo - 8 accidentes",
    riesgo: "medio",
    tipo: "cruce",
  },
  {
    id: 4,
    latitude: -34.8941,
    longitude: -56.1591,
    title: "Rivera y Av. Italia",
    description: "Zona escolar - 5 accidentes",
    riesgo: "medio",
    tipo: "cruce",
  },
  {
    id: 5,
    latitude: -34.9025,
    longitude: -56.1812,
    title: "18 de Julio y Convención",
    description: "Semáforo complejo - 8 accidentes",
    riesgo: "medio",
    tipo: "cruce",
  },
];

// ============================================
// DATOS: SEÑALIZACIÓN VIAL
// ============================================
const SEÑALES_VIALES = [
  // SEÑALES DE PARE
  {
    id: 101,
    tipo: "PARE",
    latitude: -34.9013,
    longitude: -56.1650,
    direccion: "Bvar. Artigas y Yi",
    instruccion: "Frenado completo obligatorio",
    distanciaAlerta: 100,
    icon: "🛑",
    penalizacion: "GRAVE en examen",
    riesgo: "alto",
  },
  {
    id: 102,
    tipo: "PARE",
    latitude: -34.9090,
    longitude: -56.1875,
    direccion: "Bvar. Artigas y Propios",
    instruccion: "Frenado completo obligatorio",
    distanciaAlerta: 100,
    icon: "🛑",
    penalizacion: "GRAVE en examen",
    riesgo: "alto",
  },
  {
    id: 103,
    tipo: "PARE",
    latitude: -34.9158,
    longitude: -56.1736,
    direccion: "Rondeau y Acevedo",
    instruccion: "Frenado completo obligatorio",
    distanciaAlerta: 100,
    icon: "🛑",
    penalizacion: "GRAVE en examen",
    riesgo: "alto",
  },
  
  // SEÑALES DE CEDA EL PASO
  {
    id: 201,
    tipo: "CEDA",
    latitude: -34.9027,
    longitude: -56.1815,
    direccion: "18 de Julio y Paraguay",
    instruccion: "Reducí velocidad - Cedé paso a la derecha",
    distanciaAlerta: 80,
    icon: "⚠️",
    penalizacion: "GRAVE en examen",
    riesgo: "medio",
  },
  {
    id: 202,
    tipo: "CEDA",
    latitude: -34.8943,
    longitude: -56.1593,
    direccion: "Rivera y Garibaldi",
    instruccion: "Reducí velocidad - Cedé paso",
    distanciaAlerta: 80,
    icon: "⚠️",
    penalizacion: "GRAVE en examen",
    riesgo: "medio",
  },
  
  // SEÑALES DE CONTRAMANO
  {
    id: 301,
    tipo: "CONTRAMANO",
    latitude: -34.9012,
    longitude: -56.1642,
    direccion: "Yi (entrada prohibida)",
    instruccion: "NO ENTRAR - Contramano",
    distanciaAlerta: 50,
    icon: "🚫",
    penalizacion: "MUY GRAVE - Reprobás",
    riesgo: "alto",
  },
  {
    id: 302,
    tipo: "CONTRAMANO",
    latitude: -34.9088,
    longitude: -56.1870,
    direccion: "Propios (sentido único)",
    instruccion: "NO ENTRAR - Contramano",
    distanciaAlerta: 50,
    icon: "🚫",
    penalizacion: "MUY GRAVE - Reprobás",
    riesgo: "alto",
  },
  
  // CRUCES PEATONALES (CEBRAS)
  {
    id: 401,
    tipo: "CEBRA",
    latitude: -34.9015,
    longitude: -56.1648,
    direccion: "18 de Julio altura Yi",
    instruccion: "Cedé paso a peatones SIEMPRE",
    distanciaAlerta: 60,
    icon: "🚶",
    penalizacion: "GRAVE en examen",
    riesgo: "medio",
  },
  {
    id: 402,
    tipo: "CEBRA",
    latitude: -34.9091,
    longitude: -56.1874,
    direccion: "Bvar. Artigas altura Propios",
    instruccion: "Cedé paso a peatones",
    distanciaAlerta: 60,
    icon: "🚶",
    penalizacion: "GRAVE en examen",
    riesgo: "medio",
  },
  
  // ZONAS ESCOLARES
  {
    id: 501,
    tipo: "ZONA_ESCOLAR",
    latitude: -34.8940,
    longitude: -56.1590,
    direccion: "Colegio - Av. Italia",
    instruccion: "Zona escolar - Máx 30 km/h - Horario 7-9am y 4-6pm",
    distanciaAlerta: 150,
    icon: "🏫",
    penalizacion: "GRAVE si excedés velocidad",
    riesgo: "alto",
  },
  
  // ROTONDAS
  {
    id: 601,
    tipo: "ROTONDA",
    latitude: -34.9234,
    longitude: -56.1578,
    direccion: "Rotonda Bvar. Artigas y 21 Set",
    instruccion: "Prioridad a quien está en la rotonda - Señalizá salida",
    distanciaAlerta: 120,
    icon: "🔄",
    penalizacion: "GRAVE si no cedés paso",
    riesgo: "alto",
  },
];

// Combinar todos los puntos
const TODOS_LOS_PUNTOS = [...CRUCES_PELIGROSOS, ...SEÑALES_VIALES];

// ============================================
// FUNCIONES AUXILIARES
// ============================================
const calcularDistancia = (lat1, lon1, lat2, lon2) => {
  const R = 6371e3;
  const φ1 = lat1 * Math.PI / 180;
  const φ2 = lat2 * Math.PI / 180;
  const Δφ = (lat2 - lat1) * Math.PI / 180;
  const Δλ = (lon2 - lon1) * Math.PI / 180;

  const a = Math.sin(Δφ / 2) * Math.sin(Δφ / 2) +
    Math.cos(φ1) * Math.cos(φ2) *
    Math.sin(Δλ / 2) * Math.sin(Δλ / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));

  return R * c;
};

const obtenerColorRiesgo = (riesgo) => {
  switch (riesgo) {
    case 'alto': return '#FF3B30';
    case 'medio': return '#FF9500';
    case 'bajo': return '#FFCC00';
    default: return '#34C759';
  }
};

const obtenerEmoji = (punto) => {
  if (punto.icon) return punto.icon;
  if (punto.tipo === 'cruce') return '⚠️';
  return '📍';
};

// ============================================
// COMPONENTE PRINCIPAL
// ============================================
export default function App() {
  const [ubicacion, setUbicacion] = useState(null);
  const [errorMsg, setErrorMsg] = useState(null);
  const [alertasActivas, setAlertasActivas] = useState([]);
  const [pantalla, setPantalla] = useState('mapa');

  useEffect(() => {
    obtenerUbicacion();
  }, []);

  useEffect(() => {
    if (ubicacion) {
      verificarProximidadPuntos();
    }
  }, [ubicacion]);

  const obtenerUbicacion = async () => {
    try {
      let { status } = await Location.requestForegroundPermissionsAsync();
      if (status !== 'granted') {
        setErrorMsg('Permiso de ubicación denegado');
        Alert.alert(
          'Permiso Necesario',
          'GuardiaVial necesita acceso a tu ubicación para alertarte de peligros.'
        );
        return;
      }

      let location = await Location.getCurrentPositionAsync({});
      setUbicacion(location.coords);

      Location.watchPositionAsync(
        {
          accuracy: Location.Accuracy.High,
          timeInterval: 2000,
          distanceInterval: 10,
        },
        (newLocation) => {
          setUbicacion(newLocation.coords);
        }
      );
    } catch (error) {
      setErrorMsg('Error al obtener ubicación');
      console.error(error);
    }
  };

  const verificarProximidadPuntos = () => {
    if (!ubicacion) return;

    TODOS_LOS_PUNTOS.forEach((punto) => {
      const distancia = calcularDistancia(
        ubicacion.latitude,
        ubicacion.longitude,
        punto.latitude,
        punto.longitude
      );

      const distanciaAlerta = punto.distanciaAlerta || 200;

      if (distancia < distanciaAlerta && !alertasActivas.includes(punto.id)) {
        setAlertasActivas([...alertasActivas, punto.id]);
        
        mostrarAlerta(punto, distancia);
        
        setTimeout(() => {
          setAlertasActivas(prev => prev.filter(id => id !== punto.id));
        }, 60000);
      }
    });
  };

  const mostrarAlerta = (punto, distancia) => {
    const emoji = obtenerEmoji(punto);
    let titulo = '';
    let mensaje = '';

    if (punto.tipo === 'PARE') {
      titulo = `${emoji} SEÑAL DE PARE`;
      mensaje = `${punto.direccion}\n\n${punto.instruccion}\n\n⚠️ ${punto.penalizacion}\n\nDistancia: ${Math.round(distancia)}m`;
    } else if (punto.tipo === 'CEDA') {
      titulo = `${emoji} CEDA EL PASO`;
      mensaje = `${punto.direccion}\n\n${punto.instruccion}\n\n⚠️ ${punto.penalizacion}\n\nDistancia: ${Math.round(distancia)}m`;
    } else if (punto.tipo === 'CONTRAMANO') {
      titulo = `${emoji} ¡CONTRAMANO!`;
      mensaje = `${punto.direccion}\n\n${punto.instruccion}\n\n❌ ${punto.penalizacion}\n\nDistancia: ${Math.round(distancia)}m`;
    } else if (punto.tipo === 'CEBRA') {
      titulo = `${emoji} CRUCE PEATONAL`;
      mensaje = `${punto.direccion}\n\n${punto.instruccion}\n\n⚠️ ${punto.penalizacion}\n\nDistancia: ${Math.round(distancia)}m`;
    } else if (punto.tipo === 'ZONA_ESCOLAR') {
      titulo = `${emoji} ZONA ESCOLAR`;
      mensaje = `${punto.direccion}\n\n${punto.instruccion}\n\n⚠️ ${punto.penalizacion}\n\nDistancia: ${Math.round(distancia)}m`;
    } else if (punto.tipo === 'ROTONDA') {
      titulo = `${emoji} ROTONDA ADELANTE`;
      mensaje = `${punto.direccion}\n\n${punto.instruccion}\n\n⚠️ ${punto.penalizacion}\n\nDistancia: ${Math.round(distancia)}m`;
    } else {
      titulo = `${emoji} ${punto.title}`;
      mensaje = `${punto.description}\n\nDistancia: ${Math.round(distancia)}m`;
    }

    Alert.alert(titulo, mensaje, [{ text: 'Entendido', style: 'cancel' }]);
  };

  if (errorMsg) {
    return (
      <View style={styles.container}>
        <Text style={styles.errorText}>{errorMsg}</Text>
        <TouchableOpacity style={styles.button} onPress={obtenerUbicacion}>
          <Text style={styles.buttonText}>Reintentar</Text>
        </TouchableOpacity>
      </View>
    );
  }

  if (!ubicacion) {
    return (
      <View style={styles.container}>
        <Text style={styles.loadingText}>Obteniendo tu ubicación...</Text>
      </View>
    );
  }

  return (
    <View style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.headerTitle}>🛡️ GuardiaVial</Text>
        <Text style={styles.headerSubtitle}>Manejá seguro, llegá tranquilo</Text>
      </View>

      {pantalla === 'mapa' ? (
        <>
          <MapView
            style={styles.map}
            initialRegion={{
              latitude: ubicacion.latitude,
              longitude: ubicacion.longitude,
              latitudeDelta: 0.03,
              longitudeDelta: 0.03,
            }}
            showsUserLocation={true}
            showsMyLocationButton={true}
            followsUserLocation={true}
          >
            {TODOS_LOS_PUNTOS.map((punto) => (
              <React.Fragment key={punto.id}>
                <Marker
                  coordinate={{
                    latitude: punto.latitude,
                    longitude: punto.longitude,
                  }}
                  title={punto.title || punto.tipo}
                  description={punto.description || punto.instruccion}
                  pinColor={obtenerColorRiesgo(punto.riesgo)}
                />
                
                <Circle
                  center={{
                    latitude: punto.latitude,
                    longitude: punto.longitude,
                  }}
                  radius={punto.distanciaAlerta || 200}
                  fillColor={`${obtenerColorRiesgo(punto.riesgo)}20`}
                  strokeColor={obtenerColorRiesgo(punto.riesgo)}
                  strokeWidth={2}
                />
              </React.Fragment>
            ))}
          </MapView>

          <View style={styles.footer}>
            <View style={styles.statBox}>
              <Text style={styles.statNumber}>{CRUCES_PELIGROSOS.length}</Text>
              <Text style={styles.statLabel}>Cruces</Text>
            </View>
            <View style={styles.statBox}>
              <Text style={styles.statNumber}>{SEÑALES_VIALES.length}</Text>
              <Text style={styles.statLabel}>Señales</Text>
            </View>
            <View style={styles.statBox}>
              <Text style={styles.statNumber}>{alertasActivas.length}</Text>
              <Text style={styles.statLabel}>Alertas</Text>
            </View>
            <TouchableOpacity 
              style={styles.statBox}
              onPress={() => setPantalla('info')}
            >
              <Text style={styles.statNumber}>ℹ️</Text>
              <Text style={styles.statLabel}>Info</Text>
            </TouchableOpacity>
          </View>
        </>
      ) : (
        <ScrollView style={styles.infoContainer}>
          <Text style={styles.infoTitle}>🛡️ GuardiaVial MVP</Text>
          <Text style={styles.infoSubtitle}>Tu copiloto inteligente</Text>

          <View style={styles.infoSection}>
            <Text style={styles.sectionTitle}>📍 Qué estás viendo:</Text>
            <Text style={styles.infoText}>
              • {CRUCES_PELIGROSOS.length} cruces peligrosos de Montevideo{'\n'}
              • {SEÑALES_VIALES.length} señales viales críticas{'\n'}
              • Alertas en tiempo real cuando te acercás
            </Text>
          </View>

          <View style={styles.infoSection}>
            <Text style={styles.sectionTitle}>🚦 Tipos de señales:</Text>
            <Text style={styles.infoText}>
              🛑 PARE - Frenado completo obligatorio{'\n'}
              ⚠️ CEDA EL PASO - Reducí velocidad{'\n'}
              🚫 CONTRAMANO - No entrar{'\n'}
              🚶 CEBRA - Cedé paso a peatones{'\n'}
              🏫 ZONA ESCOLAR - Máx 30 km/h{'\n'}
              🔄 ROTONDA - Prioridad a quien está dentro
            </Text>
          </View>

          <View style={styles.infoSection}>
            <Text style={styles.sectionTitle}>🎓 Modo Aprendiz:</Text>
            <Text style={styles.infoText}>
              Ideal para practicar para tu libreta de conducir.{'\n\n'}
              La app te alerta de cada señal y te enseña cómo respetarla correctamente.{'\n\n'}
              No respetar PARE o CONTRAMANO = falta GRAVE en el examen.
            </Text>
          </View>

          <View style={styles.infoSection}>
            <Text style={styles.sectionTitle}>🚀 Estado: BETA MVP</Text>
            <Text style={styles.infoText}>
              Esta es la versión inicial de prueba.{'\n\n'}
              Próximamente:{'\n'}
              • Score de conducción{'\n'}
              • Historial de viajes{'\n'}
              • +500 señales en toda la ciudad{'\n'}
              • Dashboard para escuelas de manejo
            </Text>
          </View>

          <TouchableOpacity 
            style={styles.backButton}
            onPress={() => setPantalla('mapa')}
          >
            <Text style={styles.backButtonText}>← Volver al Mapa</Text>
          </TouchableOpacity>

          <View style={{ height: 40 }} />
        </ScrollView>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#000',
  },
  header: {
    paddingTop: 50,
    paddingBottom: 15,
    paddingHorizontal: 20,
    backgroundColor: '#1C1C1E',
    borderBottomWidth: 1,
    borderBottomColor: '#38383A',
  },
  headerTitle: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#FFF',
  },
  headerSubtitle: {
    fontSize: 14,
    color: '#8E8E93',
    marginTop: 4,
  },
  map: {
    flex: 1,
  },
  footer: {
    flexDirection: 'row',
    backgroundColor: '#1C1C1E',
    paddingVertical: 20,
    paddingHorizontal: 20,
    borderTopWidth: 1,
    borderTopColor: '#38383A',
  },
  statBox: {
    flex: 1,
    alignItems: 'center',
  },
  statNumber: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#FFF',
  },
  statLabel: {
    fontSize: 12,
    color: '#8E8E93',
    marginTop: 4,
  },
  loadingText: {
    color: '#FFF',
    fontSize: 18,
    textAlign: 'center',
    marginTop: 100,
  },
  errorText: {
    color: '#FF3B30',
    fontSize: 18,
    textAlign: 'center',
    marginTop: 100,
    marginBottom: 20,
    paddingHorizontal: 20,
  },
  button: {
    backgroundColor: '#007AFF',
    paddingHorizontal: 30,
    paddingVertical: 15,
    borderRadius: 10,
    alignSelf: 'center',
  },
  buttonText: {
    color: '#FFF',
    fontSize: 16,
    fontWeight: 'bold',
  },
  infoContainer: {
    flex: 1,
    backgroundColor: '#000',
    padding: 20,
  },
  infoTitle: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#FFF',
    textAlign: 'center',
    marginTop: 20,
  },
  infoSubtitle: {
    fontSize: 16,
    color: '#8E8E93',
    textAlign: 'center',
    marginTop: 8,
    marginBottom: 30,
  },
  infoSection: {
    backgroundColor: '#1C1C1E',
    borderRadius: 12,
    padding: 20,
    marginBottom: 16,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#FFF',
    marginBottom: 12,
  },
  infoText: {
    fontSize: 14,
    color: '#8E8E93',
    lineHeight: 22,
  },
  backButton: {
    backgroundColor: '#007AFF',
    borderRadius: 12,
    padding: 16,
    alignItems: 'center',
    marginTop: 20,
  },
  backButtonText: {
    color: '#FFF',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
