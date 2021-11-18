# Vistas
As vistas están definidas por arquivos fxml que JavaFX utiliza para construír as interfaces. Atópanse na carpeta [`src/main/resources/fxml/`](https://github.com/xoko14/app-centro-estudios-DAM2AD/tree/master/src/main/resources/fxml). Para editalos utilicei o software [SceneBuiler](https://gluonhq.com/products/scene-builder/).

# Controladores
Cada vista ten asociado un controlador que manexa os eventos da propia vista. Así pois, a vista [`buscar_alumnos.fxml`](https://github.com/xoko14/app-centro-estudios-DAM2AD/blob/master/src/main/resources/fxml/buscar_alumnos.fxml) ten un controlador [`BuscarAlumnosController`](https://github.com/xoko14/app-centro-estudios-DAM2AD/blob/master/src/main/java/com/xoquin/app_db_c_estudios/controller/BuscarAlumnosController.java). Os controladores que necesiten acceder á base de datos herdan de [`DBViewController`](https://github.com/xoko14/app-centro-estudios-DAM2AD/blob/master/src/main/java/com/xoquin/app_db_c_estudios/controller/DBViewController.java) para ter unha única instancia do obxecto de acceso á base de datos.

# Lanzar as vistas
Para lanzar unha vista necesítase primeiro cargar o documento fxml
```java
FXMLLoader loader = new FXMLLoader();
loader.setLocation(getClass().getResource("/fxml/buscar_alumnos.fxml"));
```
e asignarlle un contontrolador.
```java
BuscarAlumnosController c = new BuscarAlumnosController();
loader.setController(c);
```
Este documento cargado necesítase meter nunha `Stage`, é dicir, unha ventá. A esta `Stage` cambiolle o título e o icono e fago que non se poida cambiar de tamaño. Neste paso é necesario xestionar unha `IOException` por se o arquivo fxml ao que se está facendo referencia non existe. Por último, móstrase a `Scene` co método `show()`.
```java
Parent root;
try {
    root = loader.load();
    Stage stage = new Stage();
    stage.setScene(new Scene(root));
    stage.setResizable(false);
    stage.getIcons().add(new Image("/img/icon.png"));
    stage.setTitle("Buscar Alumnos");
    stage.show();
} catch (IOException e) {
    ExceptionHandler.handle(e);
}
```

# Interacción co controlador
Cada compoñente que necesita ser accedido polo controlador ten un id propio `fx:id="btnBuscar"` ao que se fai referencia no código declarando unha variable mediante unha anotación propia de fxml:
```java
@FXML private Button btnBuscar;
```

Os eventos propios dos compoñentes xestionanse definindo no fxml o nome do método a chamar `onAction="#buscar"` que logo se define no controlador utilizando unha vez máis a anotación de fxml:
```java
@FXML
private void buscar(ActionEvent ae){
    // código
}
```

Algúns controladores necesitan inicializar certos compoñentes ou realizar certas accións antes de que a vista poida ser acccedida polo usuario. Neses casos impleméntase a clase `Initializable`, que permite definir no método `initialize(URL, ResourceBundle)` todo o que necesite ser excutado antes de que se mostre a vista. Por exemplo, no controlador `BuscarAlumnosController`:

```java
@Override
public void initialize(URL arg0, ResourceBundle arg1) {
    colNum.setCellValueFactory(new PropertyValueFactory<Alumno, Integer>("numExp"));
    colDNI.setCellValueFactory(new PropertyValueFactory<Alumno, String>("dni"));
    colNombre.setCellValueFactory(new PropertyValueFactory<Alumno, String>("nombre"));
    colApellidos.setCellValueFactory(new PropertyValueFactory<Alumno, String>("apellidos"));
    colNac.setCellValueFactory(new PropertyValueFactory<Alumno, Date>("fecha"));

    cbxBuscarPor.getItems().setAll("Todos", "Número de expediente", "DNI", "Nombre", "Apellidos", "Año de nacimiento", "DNI de profesor");
    cbxBuscarPor.getSelectionModel().selectedItemProperty().addListener(new ChangeListener<String>() {
        @Override
        public void changed(ObservableValue<? extends String> selected, String oldI, String newI) {
          selectedItem = newI;
          if(selectedItem.equals("Todos")) txtBusqueda.disableProperty().set(true);
          else txtBusqueda.disableProperty().set(false);
        }
    });
}
```
Aquí establécense as relacións entre as columnas da tabla da vista e as propiedades do obxecto `Alumno`, os items do selector de búsqueda e o listener para obter o item seleccionado no selector de búsqueda. Todas operacións que necesitan facerse antes de que o usuario teña acceso a interfaz.