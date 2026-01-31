# UI Component Instructions Added

I've created instructions for using shadcn/ui components in this project.

```markdown path=/Users/shawn/Desktop/work/udemy/github_copilot_beginner_to_pro/linkshortenerproject/docs/ui-components.md start_line=1 end_line=1
# UI Components Guidelines

## Overview

This project uses **shadcn/ui** exclusively for all UI components. Do not create custom UI components when shadcn/ui provides an equivalent.

## Core Principles

1. **Always Use shadcn/ui**: Before creating any UI element, check if shadcn/ui has a component for it
2. **No Custom Components**: Do not build custom buttons, inputs, dialogs, cards, etc. from scratch
3. **Composition Over Creation**: Combine shadcn/ui components to build complex interfaces
4. **Follow shadcn Patterns**: Use the component API and patterns as documented in shadcn/ui

## Available Components

shadcn/ui provides these components (among others):

### Form Elements
- `Button` - All button variants
- `Input` - Text inputs
- `Textarea` - Multi-line text inputs
- `Select` - Dropdowns
- `Checkbox` - Checkboxes
- `RadioGroup` - Radio buttons
- `Switch` - Toggle switches
- `Label` - Form labels

### Layout
- `Card` - Content containers
- `Separator` - Dividers
- `Tabs` - Tab navigation
- `Dialog` - Modals
- `Sheet` - Side panels
- `Accordion` - Collapsible sections

### Feedback
- `Alert` - Alert messages
- `Toast` - Notifications
- `Progress` - Progress bars
- `Skeleton` - Loading states
- `Badge` - Status indicators

### Navigation
- `NavigationMenu` - Navigation bars
- `Breadcrumb` - Breadcrumb trails
- `Pagination` - Page navigation

### Data Display
- `Table` - Data tables
- `Avatar` - User avatars
- `Tooltip` - Hover tooltips
- `Popover` - Popovers

## Installation

When adding a new shadcn/ui component:

```bash
npx shadcn-ui@latest add [component-name]
```

Example:
```bash
npx shadcn-ui@latest add button
npx shadcn-ui@latest add card
npx shadcn-ui@latest add dialog
```

## Usage Examples

### Button
```tsx
import { Button } from "@/components/ui/button"

<Button variant="default">Click me</Button>
<Button variant="destructive">Delete</Button>
<Button variant="outline">Cancel</Button>
<Button variant="ghost">Ghost</Button>
```

### Card
```tsx
import { Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter } from "@/components/ui/card"

<Card>
  <CardHeader>
    <CardTitle>Card Title</CardTitle>
    <CardDescription>Card description</CardDescription>
  </CardHeader>
  <CardContent>
    <p>Card content</p>
  </CardContent>
  <CardFooter>
    <Button>Action</Button>
  </CardFooter>
</Card>
```

### Dialog
```tsx
import { Dialog, DialogContent, DialogDescription, DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog"

<Dialog>
  <DialogTrigger asChild>
    <Button>Open Dialog</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Dialog Title</DialogTitle>
      <DialogDescription>Dialog description</DialogDescription>
    </DialogHeader>
    {/* Dialog content */}
  </DialogContent>
</Dialog>
```

### Form with Input
```tsx
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

<div className="space-y-2">
  <Label htmlFor="email">Email</Label>
  <Input id="email" type="email" placeholder="Enter email" />
</div>
```

## Styling

- shadcn/ui uses **Tailwind CSS** for styling
- Components are styled using the `className` prop
- Follow Tailwind utility-first approach
- Use shadcn/ui's built-in variants when available

```tsx
<Button className="w-full mt-4">Full Width Button</Button>
<Card className="max-w-md mx-auto">Centered Card</Card>
```

## Composition Patterns

Build complex interfaces by composing shadcn/ui components:

```tsx
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"
import { Label } from "@/components/ui/label"

function LoginForm() {
  return (
    <Card className="w-full max-w-md">
      <CardHeader>
        <CardTitle>Login</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        <div className="space-y-2">
          <Label htmlFor="email">Email</Label>
          <Input id="email" type="email" />
        </div>
        <div className="space-y-2">
          <Label htmlFor="password">Password</Label>
          <Input id="password" type="password" />
        </div>
        <Button className="w-full">Sign In</Button>
      </CardContent>
    </Card>
  )
}
```

## Reference

- Official Documentation: https://ui.shadcn.com
- Component Examples: https://ui.shadcn.com/docs/components
- Installation Guide: https://ui.shadcn.com/docs/installation

## Do's and Don'ts

### ✅ Do
- Use shadcn/ui components for all UI elements
- Compose components to build complex interfaces
- Use Tailwind classes for custom styling
- Follow shadcn/ui component API patterns

### ❌ Don't
- Create custom button/input/card components from scratch
- Use other UI libraries alongside shadcn/ui
- Ignore available shadcn/ui components
- Build complex UI elements without checking shadcn/ui first
