# Implementation Guide - React Components & Code Examples

## Project Structure

```
ubersaudi/
├── mobile-apps/
│   ├── passenger-app/          # React Native (Expo) or Flutter
│   │   ├── src/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── navigation/
│   │   ├── store/             # Redux/Zustand for state
│   │   ├── services/          # API calls, analytics
│   │   ├── utils/
│   │   ├── hooks/
│   │   ├── theme/             # Design tokens
│   │   ├── assets/            # Images, fonts, icons
│   │   └── App.tsx
│   │
│   └── driver-app/            # Same structure as passenger
│       ├── src/
│       ├── screens/
│       ├── components/
│       └── ...
│
├── web-dashboards/
│   ├── admin-dashboard/       # React/Next.js
│   │   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── store/
│   │   ├── theme/
│   │   └── ...
│   │
│   ├── support-dashboard/     # Same structure
│   └── fleet-dashboard/       # Same structure
│
├── design-system/
│   ├── components/            # Storybook stories
│   ├── tokens/
│   ├── icons/
│   └── ...
│
├── docs/
│   ├── DESIGN-TOKENS.md
│   ├── COMPONENT-LIBRARY.md
│   ├── USER-FLOWS.md
│   ├── MICRO-INTERACTIONS.md
│   └── ...
│
└── backend/
    ├── api/                   # Node.js/Python API
    ├── services/
    ├── models/
    └── ...
```

---

## Core Design System Implementation

### Theme Configuration (React/TypeScript)

```typescript
// theme/colors.ts
export const colors = {
  primary: '#0EA5E9',
  primaryDark: '#0284C7',
  primaryLight: '#7DD3FC',
  secondary: '#10B981',
  accent: '#F59E0B',
  error: '#EF4444',
  
  neutral: {
    50: '#F9FAFB',
    100: '#F3F4F6',
    200: '#E5E7EB',
    300: '#D1D5DB',
    400: '#9CA3AF',
    500: '#6B7280',
    600: '#4B5563',
    700: '#374151',
    800: '#1F2937',
    900: '#111827',
  },
  
  bg: '#F8FAFC',
  bgDark: '#0F172A',
  surface: '#FFFFFF',
  
  text: {
    primary: '#0F172A',
    secondary: '#6B7280',
    tertiary: '#9CA3AF',
    inverse: '#FFFFFF',
  },
};

// theme/typography.ts
export const typography = {
  fontFamily: {
    arabic: '"Cairo", "IBM Plex Sans Arabic", sans-serif',
    latin: '-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif',
  },
  
  fontSize: {
    xs: '11px',
    sm: '12px',
    base: '14px',
    lg: '16px',
    xl: '18px',
    '2xl': '20px',
    '3xl': '24px',
    '4xl': '28px',
    '5xl': '32px',
    '6xl': '40px',
    '7xl': '48px',
  },
  
  fontWeight: {
    light: 300,
    normal: 400,
    medium: 500,
    semibold: 600,
    bold: 700,
  },
  
  lineHeight: {
    tight: 1.25,
    snug: 1.375,
    normal: 1.5,
    relaxed: 1.625,
    loose: 2,
  },
};

// theme/spacing.ts
export const spacing = {
  xs: '4px',
  sm: '8px',
  md: '12px',
  lg: '16px',
  xl: '20px',
  '2xl': '24px',
  '3xl': '32px',
  '4xl': '40px',
  '5xl': '48px',
  '6xl': '56px',
};

// theme/shadows.ts
export const shadows = {
  sm: '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
  base: '0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06)',
  md: '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)',
  lg: '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)',
  xl: '0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)',
  '2xl': '0 25px 50px -12px rgba(0, 0, 0, 0.25)',
  
  soft: {
    md: '0 8px 24px -4px rgba(0, 0, 0, 0.08), 0 2px 8px -2px rgba(0, 0, 0, 0.04)',
    lg: '0 12px 32px -8px rgba(0, 0, 0, 0.12), 0 4px 12px -4px rgba(0, 0, 0, 0.06)',
    xl: '0 16px 48px -12px rgba(0, 0, 0, 0.15), 0 6px 16px -6px rgba(0, 0, 0, 0.08)',
  },
};

// theme/index.ts
export const theme = {
  colors,
  typography,
  spacing,
  shadows,
  
  radius: {
    xs: '4px',
    sm: '8px',
    md: '12px',
    lg: '16px',
    xl: '20px',
    '2xl': '24px',
    full: '50%',
  },
  
  transitions: {
    fast: '150ms',
    base: '250ms',
    slow: '350ms',
    slower: '500ms',
    
    easing: {
      in: 'cubic-bezier(0.4, 0, 1, 1)',
      out: 'cubic-bezier(0, 0, 0.2, 1)',
      inOut: 'cubic-bezier(0.4, 0, 0.2, 1)',
      outSine: 'cubic-bezier(0.39, 0.575, 0.565, 1)',
      outElastic: 'cubic-bezier(0.175, 0.885, 0.32, 1.275)',
    },
  },
  
  breakpoints: {
    mobile: '320px',
    tablet: '768px',
    desktop: '1024px',
    wide: '1280px',
  },
};

export default theme;
```

---

## Core Components (React)

### Button Component

```tsx
// components/Button.tsx
import React from 'react';
import styled from 'styled-components';
import theme from '../theme';

type ButtonVariant = 'primary' | 'secondary' | 'tertiary' | 'outline';
type ButtonSize = 'sm' | 'md' | 'lg' | 'xl';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  loading?: boolean;
  fullWidth?: boolean;
  icon?: React.ReactNode;
  iconPosition?: 'left' | 'right';
}

const StyledButton = styled.button<ButtonProps>`
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: ${theme.spacing.sm};
  
  font-family: ${theme.typography.fontFamily.arabic};
  font-size: ${theme.typography.fontSize.lg};
  font-weight: ${theme.typography.fontWeight.medium};
  
  border: none;
  border-radius: ${theme.radius.lg};
  cursor: pointer;
  
  transition: all ${theme.transitions.fast} ${theme.transitions.easing.out};
  
  /* Size variants */
  ${props => {
    switch (props.size) {
      case 'sm':
        return `
          padding: ${theme.spacing.sm} ${theme.spacing.md};
          height: 32px;
          font-size: ${theme.typography.fontSize.sm};
        `;
      case 'md':
        return `
          padding: ${theme.spacing.md} ${theme.spacing.lg};
          height: 40px;
        `;
      case 'lg':
        return `
          padding: ${theme.spacing.lg} ${theme.spacing.xl};
          height: 48px;
        `;
      case 'xl':
      default:
        return `
          padding: ${theme.spacing.lg} ${theme.spacing.2xl};
          height: 56px;
        `;
    }
  }}
  
  /* Variant styles */
  ${props => {
    switch (props.variant) {
      case 'primary':
        return `
          background-color: ${theme.colors.primary};
          color: ${theme.colors.text.inverse};
          box-shadow: ${theme.shadows.soft.md};
          
          &:hover:not(:disabled) {
            background-color: ${theme.colors.primaryDark};
            box-shadow: ${theme.shadows.soft.lg};
          }
          
          &:active:not(:disabled) {
            transform: scale(0.96);
          }
        `;
      case 'secondary':
        return `
          background-color: ${theme.colors.primaryLight}30;
          color: ${theme.colors.primaryDark};
          border: 1px solid ${theme.colors.primaryLight};
          
          &:hover:not(:disabled) {
            background-color: ${theme.colors.primaryLight}50;
          }
        `;
      case 'tertiary':
        return `
          background-color: transparent;
          color: ${theme.colors.primary};
          
          &:hover:not(:disabled) {
            background-color: ${theme.colors.primary}10;
          }
        `;
      case 'outline':
        return `
          background-color: transparent;
          color: ${theme.colors.text.primary};
          border: 1px solid ${theme.colors.neutral[300]};
          
          &:hover:not(:disabled) {
            border-color: ${theme.colors.text.primary};
            background-color: ${theme.colors.neutral[50]};
          }
        `;
      default:
        return '';
    }
  }}
  
  /* Full width */
  ${props => props.fullWidth && `width: 100%;`}
  
  /* Disabled state */
  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  
  /* Loading state */
  ${props => props.loading && `
    pointer-events: none;
    opacity: 0.8;
  `}
`;

const Spinner = styled.span`
  display: inline-block;
  width: 16px;
  height: 16px;
  border: 2px solid currentColor;
  border-top-color: transparent;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  
  @keyframes spin {
    to { transform: rotate(360deg); }
  }
`;

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({
    variant = 'primary',
    size = 'lg',
    loading = false,
    fullWidth = false,
    icon,
    iconPosition = 'left',
    children,
    disabled,
    ...props
  }, ref) => {
    return (
      <StyledButton
        ref={ref}
        variant={variant}
        size={size}
        fullWidth={fullWidth}
        disabled={disabled || loading}
        {...props}
      >
        {loading && <Spinner />}
        {icon && iconPosition === 'left' && icon}
        {children}
        {icon && iconPosition === 'right' && icon}
      </StyledButton>
    );
  }
);

Button.displayName = 'Button';

export default Button;
```

### Input Component

```tsx
// components/Input.tsx
import React, { forwardRef } from 'react';
import styled from 'styled-components';
import theme from '../theme';

interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: boolean;
  errorMessage?: string;
  label?: string;
  icon?: React.ReactNode;
  iconPosition?: 'left' | 'right';
}

const Container = styled.div`
  display: flex;
  flex-direction: column;
  gap: ${theme.spacing.xs};
  width: 100%;
`;

const Label = styled.label`
  font-size: ${theme.typography.fontSize.sm};
  font-weight: ${theme.typography.fontWeight.medium};
  color: ${theme.colors.text.primary};
`;

const InputWrapper = styled.div<{ error?: boolean }>`
  display: flex;
  align-items: center;
  gap: ${theme.spacing.sm};
  
  position: relative;
  height: 44px;
  padding: ${theme.spacing.md} ${theme.spacing.lg};
  
  border: 1px solid ${props => props.error ? theme.colors.error : theme.colors.neutral[200]};
  border-radius: ${theme.radius.md};
  background-color: ${theme.colors.surface};
  
  transition: all ${theme.transitions.fast} ${theme.transitions.easing.out};
  
  &:focus-within {
    border-color: ${theme.colors.primary};
    box-shadow: ${theme.shadows.md}, 0 0 0 3px ${theme.colors.primary}15;
  }
  
  ${props => props.error && `
    border-color: ${theme.colors.error};
    background-color: ${theme.colors.error}05;
  `}
`;

const StyledInput = styled.input`
  flex: 1;
  
  border: none;
  background: none;
  
  font-family: ${theme.typography.fontFamily.arabic};
  font-size: ${theme.typography.fontSize.lg};
  color: ${theme.colors.text.primary};
  
  &::placeholder {
    color: ${theme.colors.text.tertiary};
  }
  
  &:focus {
    outline: none;
  }
`;

const IconWrapper = styled.div`
  display: flex;
  align-items: center;
  justify-content: center;
  color: ${theme.colors.text.tertiary};
`;

const ErrorMessage = styled.span`
  font-size: ${theme.typography.fontSize.xs};
  color: ${theme.colors.error};
  margin-top: ${theme.spacing.xs};
`;

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({
    error = false,
    errorMessage,
    label,
    icon,
    iconPosition = 'left',
    ...props
  }, ref) => {
    return (
      <Container>
        {label && <Label htmlFor={props.id}>{label}</Label>}
        <InputWrapper error={error}>
          {icon && iconPosition === 'left' && <IconWrapper>{icon}</IconWrapper>}
          <StyledInput ref={ref} {...props} />
          {icon && iconPosition === 'right' && <IconWrapper>{icon}</IconWrapper>}
        </InputWrapper>
        {error && errorMessage && <ErrorMessage>{errorMessage}</ErrorMessage>}
      </Container>
    );
  }
);

Input.displayName = 'Input';

export default Input;
```

### Card Component

```tsx
// components/Card.tsx
import React from 'react';
import styled from 'styled-components';
import theme from '../theme';

interface CardProps extends React.HTMLAttributes<HTMLDivElement> {
  elevated?: boolean;
  interactive?: boolean;
  selected?: boolean;
}

const StyledCard = styled.div<CardProps>`
  padding: ${theme.spacing.lg};
  
  background-color: ${theme.colors.surface};
  border: 2px solid transparent;
  border-radius: ${theme.radius.lg};
  
  box-shadow: ${props => props.elevated ? theme.shadows.soft.md : theme.shadows.sm};
  
  transition: all ${theme.transitions.base} ${theme.transitions.easing.outSine};
  
  ${props => props.interactive && `
    cursor: pointer;
    
    &:hover {
      box-shadow: ${theme.shadows.soft.lg};
      transform: translateY(-4px);
    }
    
    &:active {
      transform: scale(0.98);
    }
  `}
  
  ${props => props.selected && `
    border-color: ${theme.colors.primary};
    box-shadow: ${theme.shadows.soft.lg};
  `}
`;

export const Card: React.FC<CardProps> = React.forwardRef<HTMLDivElement, CardProps>(
  ({ children, ...props }, ref) => (
    <StyledCard ref={ref} {...props}>
      {children}
    </StyledCard>
  )
);

Card.displayName = 'Card';

export default Card;
```

---

## Animation Utilities (React/Framer Motion)

```tsx
// animations/useButtonPress.ts
import { useSpring } from '@react-spring/web';

export const useButtonPress = () => {
  const [spring, api] = useSpring(() => ({
    scale: 1,
    opacity: 1,
  }));

  const handleMouseDown = () => {
    api.start({
      scale: 0.96,
      opacity: 0.95,
      config: { duration: 60 },
    });
  };

  const handleMouseUp = () => {
    api.start({
      scale: 1,
      opacity: 1,
      config: { duration: 120 },
    });
  };

  return {
    style: spring,
    onMouseDown: handleMouseDown,
    onMouseUp: handleMouseUp,
    onMouseLeave: handleMouseUp,
  };
};
```

---

## Hooks

```tsx
// hooks/useRTL.ts
export const useRTL = () => {
  const [isRTL, setIsRTL] = React.useState(false);

  React.useEffect(() => {
    const htmlDir = document.documentElement.dir;
    setIsRTL(htmlDir === 'rtl' || /ar|he|fa|ur/i.test(navigator.language));
  }, []);

  return isRTL;
};

// hooks/usePrefersReducedMotion.ts
export const usePrefersReducedMotion = () => {
  const [prefersReduced, setPrefersReduced] = React.useState(false);

  React.useEffect(() => {
    const mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
    setPrefersReduced(mediaQuery.matches);

    const listener = (e: MediaQueryListEvent) => setPrefersReduced(e.matches);
    mediaQuery.addEventListener('change', listener);

    return () => mediaQuery.removeEventListener('change', listener);
  }, []);

  return prefersReduced;
};

// hooks/useHapticFeedback.ts
export const useHapticFeedback = () => {
  const trigger = (pattern: number | number[] = 10) => {
    if ('vibrate' in navigator) {
      navigator.vibrate(pattern);
    }
  };

  return {
    light: () => trigger(10),
    medium: () => trigger(30),
    heavy: () => trigger(50),
    success: () => trigger([10, 5, 10]),
    error: () => trigger([50, 20, 50]),
  };
};
```

---

## Screen Examples

### Passenger Home Screen (React Native)

```tsx
// screens/PassengerHomeScreen.tsx
import React, { useState } from 'react';
import { View, StyleSheet, SafeAreaView } from 'react-native';
import MapView from 'react-native-maps';
import { Button, Input, Card } from '../components';
import theme from '../theme';

export const PassengerHomeScreen = () => {
  const [destination, setDestination] = useState('');

  return (
    <SafeAreaView style={styles.container}>
      <MapView style={styles.map} />
      
      <View style={styles.overlay}>
        <View style={styles.searchBar}>
          <Input
            placeholder="إلى أين؟"
            value={destination}
            onChangeText={setDestination}
          />
        </View>

        <View style={styles.shortcuts}>
          {/* Quick action buttons */}
        </View>
      </View>

      <View style={styles.bottomActions}>
        <Button
          variant="primary"
          size="lg"
          fullWidth
          onPress={() => {
            // Navigate to ride selection
          }}
        >
          ابحث عن راحلة
        </Button>
      </View>
    </SafeAreaView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: theme.colors.bg,
  },
  map: {
    flex: 1,
  },
  overlay: {
    position: 'absolute',
    top: 0,
    left: 0,
    right: 0,
    padding: parseInt(theme.spacing.lg),
  },
  searchBar: {
    marginBottom: parseInt(theme.spacing.lg),
  },
  shortcuts: {
    flexDirection: 'row',
    gap: parseInt(theme.spacing.md),
  },
  bottomActions: {
    position: 'absolute',
    bottom: 0,
    left: 0,
    right: 0,
    padding: parseInt(theme.spacing.lg),
  },
});
```

---

This provides a solid foundation for implementing the complete UberSaudi platform. The design system is modular, reusable, and follows industry best practices for premium ride-hailing applications.
