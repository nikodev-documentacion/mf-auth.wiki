### Iniciando el proyecto


***

Comenzamos creando el proyecto con vite instalamos el plugin **@originjs/vite-plugin-federation** y realizamos la configuración inicial de vite.

```
import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";
import federation from "@originjs/vite-plugin-federation";

export default defineConfig(({ mode }) => {
  Object.assign(process.env, loadEnv(mode, process.cwd(), ""));

  return {
    plugins: [
      react(),
      federation({
        filename: "mf-auth-entry.js",
        name: "mf-auth",
        exposes: {},
        remotes: {
          "mfe-shell": process.env.VITE_MFE_SHELL, // url del App-Shell entrypoint
        },
        shared: ["react", "react-dom"],
      }),
    ],
    build: {
      modulePreload: false,
      target: "exnext",
      minify: false,
      cssCodeSplit: false,
    },

    base: process.env.VITE_BASENAME,
  };
});

```

***

### Primer render

- Realicemos el primer render del CardContainer.
- Haremos uso de **react-error-boundary** para contener posibles errores de render.
- Creamos un componente reutilizable(ver el componente WithErrorBundary)
- Declaremos el módulo en global.d.ts
- Con esto definimos nuestro componente remoto 

```
import { Suspense, lazy } from "react";
import { WithErrorBoundary } from "../components/WithErrorBoundary";

const CardContainer = lazy(() => import("mfe-shell/CardContainer"));

interface Props {
  children?: JSX.Element | JSX.Element[];
  [x: string]: any;
}

export default ({ children, ...rest }: Props) => (
  <Suspense fallback={<>Cargando...</>}>
    <WithErrorBoundary>
      <CardContainer {...rest}>{children}</CardContainer>
    </WithErrorBoundary>
  </Suspense>
);

```

***

### Uso del componente CardContainer

```
import CardContainer from "./remotes/CardContainer";

export default () => {
  return (
    <CardContainer title="CardContainer consumido" showImage>
      <p style={{ textAlign: "center", padding: "4em" }}>
        Lorem ipsum dolor sit amet, consectetur adipisicing elit. Dolores quae
        beatae illum suscipit laboriosam, ratione harum dignissimos voluptatem
        eveniet non quia commodi distinctio aliquid provident nemo reprehenderit
        odio quaerat facere.
      </p>
      <div style={{ textAlign: "center", marginBottom: "3em" }}>
        <button
          style={{
            width: 130,
            height: 30,
            fontSize: 10,
            fontWeight: "bold",
            background: "royalblue",
            color: "white",
            border: 0,
            borderRadius: "5px",
            textTransform: "uppercase",
            boxShadow: "2px 4px 6px 1px rgba(0,0,0,0.5)",
          }}
        >
          Ir al Inicio
        </button>
      </div>
    </CardContainer>
  );
};

```

De esta forma si ponemos a correr mfe-shell tendremos nuestro primer render de lo contario aparecerá un mensaje de error.


![.](https://github.com/pmNiko/mf-auth/blob/main/images/card-container.png?raw=true)






